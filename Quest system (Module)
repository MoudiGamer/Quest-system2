--[[
	Quest System - Dynamic NPC dialogue and quest management
	
	Built this to handle complex quest chains with branching dialogue trees.
	Main challenge was syncing quest state between server and client while
	keeping everything secure (no exploits letting players complete quests instantly).
	
	How it works:
	- NPCs use ProximityPrompts for interactions
	- Dialogue flows through a node-based system (like a state machine)
	- Quest objectives can be triggered by various events (TalkTo, Collect, Kill, etc)
	- Everything saves to DataStore so players dont lose progress
	- RunService.Heartbeat checks if players walk too far during dialogue
--]]

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local DataStoreService = game:GetService("DataStoreService")
local RunService = game:GetService("RunService")

-- using OOP pattern with metatables - makes it cleaner to manage state
local QuestSystem = {}
QuestSystem.__index = QuestSystem

-- config stuff
local DATASTORE_NAME = "PlayerQuestData_v1" -- v1 in case i need to change the data structure later
local DIALOGUE_TIMEOUT_DISTANCE = 15 -- how far player can walk before dialogue auto-closes

-- these need to be module-level so all functions can access them
local QuestDataStore = nil
local datastoreEnabled = false -- stays false in studio testing, true in published game

-- setting up RemoteEvents - using a folder to keep ReplicatedStorage organized
-- instead of just dumping remotes everywhere
local RemoteFolder = ReplicatedStorage:FindFirstChild("QuestSystemRemotes")
if not RemoteFolder then
	RemoteFolder = Instance.new("Folder")
	RemoteFolder.Name = "QuestSystemRemotes"
	RemoteFolder.Parent = ReplicatedStorage
end

-- helper function to create or get existing remotes
-- prevents duplicate remotes if the script reloads during testing
local function getRemote(name, className)
	local remote = RemoteFolder:FindFirstChild(name) or Instance.new(className)
	remote.Name = name
	remote.Parent = RemoteFolder
	return remote
end

-- client-server communication channels
local ShowDialogueEvent = getRemote("ShowDialogue", "RemoteEvent")
local DialogueChoiceEvent = getRemote("DialogueChoice", "RemoteEvent")
local UpdateQuestUIEvent = getRemote("UpdateQuestUI", "RemoteEvent")
local QuestCompleteEvent = getRemote("QuestComplete", "RemoteEvent")
local ShowNotificationEvent = getRemote("ShowNotification", "RemoteEvent")
local EndDialogueEvent = getRemote("EndDialogue", "RemoteEvent")

-- constructor - initializes the quest system singleton
function QuestSystem.new()
	local self = setmetatable({}, QuestSystem)
	
	-- core data tables
	self.PlayerData = {} -- stores each players quest progress, active quests, etc
	self.Quests = {} -- quest definitions (what needs to be done, rewards, etc)
	self.Dialogues = {} -- dialogue trees for NPCs
	self.NPCs = {} -- NPC metadata (what quests they offer, dialogue IDs, etc)
	
	self:InitializeDataStore()
	self:SetupEventHandlers()
	self:StartHeartbeat()
	
	-- make sure we save everyones data when server shuts down
	-- this is critical - without it players lose progress on server restart
	game:BindToClose(function()
		for _, player in ipairs(Players:GetPlayers()) do
			self:SavePlayerData(player)
		end
		task.wait(1) -- give async operations time to finish
	end)

	-- handle players who joined before this script ran
	for _, player in ipairs(Players:GetPlayers()) do
		task.spawn(function()
			self:OnPlayerAdded(player)
		end)
	end
	
	return self
end

-- try to connect to DataStore - gracefully handles studio environment where it might fail
function QuestSystem:InitializeDataStore()
	local success, err = pcall(function()
		QuestDataStore = DataStoreService:GetDataStore(DATASTORE_NAME)
		datastoreEnabled = true
	end)
	
	if success then
		print("QuestSystem: DataStore enabled")
	else
		-- in studio, DataStores are disabled by default - this isnt an error
		warn("QuestSystem: DataStore not available - " .. tostring(err))
	end
end

-- wire up all the event listeners for player joining/leaving and client interactions
function QuestSystem:SetupEventHandlers()
	Players.PlayerAdded:Connect(function(player)
		self:OnPlayerAdded(player)
	end)
	
	Players.PlayerRemoving:Connect(function(player)
		self:OnPlayerRemoving(player)
	end)
	
	-- when player clicks a dialogue choice, handle it server-side
	DialogueChoiceEvent.OnServerEvent:Connect(function(player, choiceIndex)
		self:HandleDialogueChoice(player, choiceIndex)
	end)

	-- let clients request to close dialogue (X button or ESC key)
	EndDialogueEvent.OnServerEvent:Connect(function(player)
		self:EndDialogue(player)
	end)
end

-- runs every frame to check if players have walked too far from NPCs during dialogue
-- prevents exploits where players could spam-accept quests from across the map
function QuestSystem:StartHeartbeat()
	RunService.Heartbeat:Connect(function()
		for player, data in pairs(self.PlayerData) do
			if data.CurrentDialogue and data.CurrentDialogue.NPC then
				local npc = data.CurrentDialogue.NPC
				local character = player.Character
				if character and character:FindFirstChild("HumanoidRootPart") then
					local distance = (character.HumanoidRootPart.Position - npc.PrimaryPart.Position).Magnitude
					if distance > DIALOGUE_TIMEOUT_DISTANCE then
						self:EndDialogue(player)
						print("QuestSystem: Ended dialogue for " .. player.Name .. " due to distance")
					end
				end
			end
		end
	end)
end

-- define a new quest - called from separate quest definition scripts
-- questData should contain: Name, Description, Objectives array, Rewards table, etc
function QuestSystem:DefineQuest(questId, questData)
	self.Quests[questId] = {
		Id = questId,
		Name = questData.Name,
		Description = questData.Description,
		Objectives = questData.Objectives, -- array of {Type, Target, Required, Description}
		Rewards = questData.Rewards or {}, -- eg {Gold = 100, Experience = 50}
		Prerequisites = questData.Prerequisites or {}, -- array of quest IDs that must be completed first
		OnComplete = questData.OnComplete, -- optional callback function
		Repeatable = questData.Repeatable or false -- can the quest be done multiple times?
	}
end

-- define a dialogue tree - nodes connect to each other creating branching conversations
function QuestSystem:DefineDialogue(dialogueId, dialogueData)
	self.Dialogues[dialogueId] = {
		Id = dialogueId,
		Nodes = dialogueData.Nodes, -- dictionary of node IDs to node data
		StartNode = dialogueData.StartNode or "start" -- which node to begin at
	}
end

-- register an NPC model so it can be interacted with
-- npcData needs: Name, DialogueId, and optionally QuestsOffered, InteractionRange
function QuestSystem:RegisterNPC(npcModel, npcData)
	if not npcModel or not npcModel:IsA("Model") then
		warn("QuestSystem: Invalid NPC model")
		return
	end

	self.NPCs[npcModel] = {
		Name = npcData.Name,
		DialogueId = npcData.DialogueId,
		QuestsOffered = npcData.QuestsOffered or {},
		InteractionRange = npcData.InteractionRange or 10
	}

	self:SetupNPCInteraction(npcModel)
	print("QuestSystem: Registered NPC " .. npcData.Name)
end

-- add a ProximityPrompt to the NPC so players can interact with it
-- chose ProximityPrompts over ClickDetectors because they have better mobile support
function QuestSystem:SetupNPCInteraction(npcModel)
	-- try to find the best part to attach the prompt to
	local interactionPart = npcModel:FindFirstChild("Head") or npcModel:FindFirstChild("HumanoidRootPart") or npcModel.PrimaryPart
	if not interactionPart then
		warn("QuestSystem: NPC missing interaction part (Head/HRP): " .. npcModel.Name)
		return
	end

	-- clean up old prompt if script reloaded
	local existingPrompt = interactionPart:FindFirstChild("QuestPrompt")
	if existingPrompt then existingPrompt:Destroy() end

	local proximityPrompt = Instance.new("ProximityPrompt")
	proximityPrompt.Name = "QuestPrompt"
	proximityPrompt.ActionText = "Talk"
	proximityPrompt.ObjectText = self.NPCs[npcModel].Name
	proximityPrompt.MaxActivationDistance = self.NPCs[npcModel].InteractionRange
	proximityPrompt.RequiresLineOfSight = false -- can talk through walls, feels better for gameplay
	proximityPrompt.Parent = interactionPart

	-- store reference so we can disable it during dialogue
	self.NPCs[npcModel].ProximityPrompt = proximityPrompt

	proximityPrompt.Triggered:Connect(function(player)
		-- pcall prevents one players error from breaking the system for everyone
		local success, err = pcall(function()
			self:StartDialogue(player, npcModel)
		end)
		if not success then
			warn("QuestSystem: Error starting dialogue: " .. tostring(err))
		end
	end)
end

-- initialize player when they join - set up leaderstats and load their saved data
function QuestSystem:OnPlayerAdded(player)
	-- create leaderstats folder - shows up on player list
	local leaderstats = player:FindFirstChild("leaderstats") or Instance.new("Folder")
	leaderstats.Name = "leaderstats"
	leaderstats.Parent = player

	-- only create Gold if it doesnt exist (might already be created by economy system)
	if not leaderstats:FindFirstChild("Gold") then
		local gold = Instance.new("IntValue")
		gold.Name = "Gold"
		gold.Value = 0
		gold.Parent = leaderstats
	end

	if not leaderstats:FindFirstChild("Experience") then
		local experience = Instance.new("IntValue")
		experience.Name = "Experience"
		experience.Value = 0
		experience.Parent = leaderstats
	end

	self:InitializePlayerData(player)
	self:LoadPlayerData(player)
	
	-- debug commands - useful during development
	player.Chatted:Connect(function(message)
		if message == "/resetquests" then
			self:ResetPlayerData(player)
		elseif message == "/checkquests" then
			local data = self.PlayerData[player]
			if data then
				print("Active Quests:", table.concat(data.ActiveQuests, ", "))
			end
		end
	end)

	-- end dialogue if player dies - prevents weird state bugs
	player.CharacterAdded:Connect(function(character)
		local humanoid = character:WaitForChild("Humanoid")
		humanoid.Died:Connect(function()
			self:EndDialogue(player)
		end)
	end)
end

-- save players data and clean up when they leave
function QuestSystem:OnPlayerRemoving(player)
	self:SavePlayerData(player)
	self.PlayerData[player] = nil -- free up memory
end

-- set up blank data structure for new player
function QuestSystem:InitializePlayerData(player)
	self.PlayerData[player] = {
		ActiveQuests = {}, -- quest IDs currently in progress
		CompletedQuests = {}, -- quest IDs that have been finished
		QuestProgress = {}, -- detailed progress for each active quest
		DialogueHistory = {}, -- track which dialogue nodes have been seen (for branching)
		CurrentDialogue = nil -- currently active dialogue session
	}
end

-- wipe players quest data - mainly for testing
function QuestSystem:ResetPlayerData(player)
	self:InitializePlayerData(player)
	self:SyncQuestsToClient(player)
	self:SavePlayerData(player)
	print("QuestSystem: Reset data for " .. player.Name)
end

-- load player data from DataStore - happens when they join
function QuestSystem:LoadPlayerData(player)
	if not datastoreEnabled then
		-- still sync empty data to client even if DataStore isnt available
		self:SyncQuestsToClient(player)
		return
	end

	local success, err = pcall(function()
		local data = QuestDataStore:GetAsync("Player_" .. player.UserId)
		if data then
			-- restore saved data
			self.PlayerData[player].CompletedQuests = data.CompletedQuests or {}
			self.PlayerData[player].ActiveQuests = data.ActiveQuests or {}
			self.PlayerData[player].QuestProgress = data.QuestProgress or {}
			self.PlayerData[player].DialogueHistory = data.DialogueHistory or {}
			print("QuestSystem: Successfully loaded data for " .. player.Name)
		else
			print("QuestSystem: No existing data for " .. player.Name)
		end
	end)

	if not success then
		warn("QuestSystem: Failed to load data for " .. player.Name .. ": " .. tostring(err))
	end

	self:SyncQuestsToClient(player)
end

-- save player data to DataStore - happens on leave and periodically
function QuestSystem:SavePlayerData(player)
	if not datastoreEnabled or not self.PlayerData[player] then return end

	local success, err = pcall(function()
		QuestDataStore:SetAsync("Player_" .. player.UserId, {
			CompletedQuests = self.PlayerData[player].CompletedQuests,
			ActiveQuests = self.PlayerData[player].ActiveQuests,
			QuestProgress = self.PlayerData[player].QuestProgress,
			DialogueHistory = self.PlayerData[player].DialogueHistory
		})
	end)

	if success then
		print("QuestSystem: Successfully saved data for " .. player.Name)
	else
		warn("QuestSystem: Failed to save data for " .. player.Name .. ": " .. tostring(err))
	end
end

--[[
	DIALOGUE SYSTEM
	uses a node-based state machine. each node can have:
	- Text (what the NPC says)
	- Choices (player response options)
	- Conditions (requirements to see this node)
	- Actions (side effects when node is shown)
	- AlternateNode (fallback if condition fails)
--]]

-- begin a dialogue conversation with an NPC
function QuestSystem:StartDialogue(player, npcModel)
	local npcData = self.NPCs[npcModel]
	if not npcData then return end

	local dialogue = self.Dialogues[npcData.DialogueId]
	if not dialogue then return end

	local playerData = self.PlayerData[player]
	if not playerData then return end

	-- close existing dialogue if player somehow has one open
	if playerData.CurrentDialogue then
		self:EndDialogue(player)
		task.wait(0.1) -- small delay prevents race conditions
	end

	-- initialize dialogue session
	playerData.CurrentDialogue = {
		DialogueId = npcData.DialogueId,
		CurrentNode = dialogue.StartNode,
		NPC = npcModel
	}

	-- disable the prompt so player cant spam-click it during conversation
	if npcData.ProximityPrompt then
		npcData.ProximityPrompt.Enabled = false
	end

	-- check if any quest objectives involve talking to this NPC
	self:TriggerQuestEvent(player, "TalkTo", npcData.Name)
	
	task.wait(0.05) -- brief delay for network latency
	self:ProcessDialogueNode(player, dialogue.StartNode)
end

-- process a single dialogue node and send it to the client
function QuestSystem:ProcessDialogueNode(player, nodeId)
	local playerData = self.PlayerData[player]
	if not playerData or not playerData.CurrentDialogue then return end

	local dialogue = self.Dialogues[playerData.CurrentDialogue.DialogueId]
	local node = dialogue.Nodes[nodeId]

	if not node then
		-- invalid node, just end dialogue
		self:EndDialogue(player)
		return
	end

	playerData.CurrentDialogue.CurrentNode = nodeId

	-- check if player meets requirements to see this node
	-- used for things like "only show this if player has completed X quest"
	if node.Condition and not node.Condition(player, self) then
		if node.AlternateNode then
			-- redirect to alternate dialogue path
			self:ProcessDialogueNode(player, node.AlternateNode)
		else
			self:EndDialogue(player)
		end
		return
	end

	-- execute node action if present (eg give quest, take item, etc)
	if node.Action then
		pcall(function() node.Action(player, self) end)
	end

	-- build list of available choices, filtering out choices with failed conditions
	local choices = {}
	if node.Choices then
		for i, choice in ipairs(node.Choices) do
			if not choice.Condition or choice.Condition(player, self) then
				table.insert(choices, {Text = choice.Text, Index = i})
			end
		end
	end

	-- send dialogue data to client for display
	ShowDialogueEvent:FireClient(player, {
		Speaker = self.NPCs[playerData.CurrentDialogue.NPC].Name,
		Text = node.Text,
		Choices = choices,
		IsEnd = node.IsEnd or false
	})

	-- auto-close dialogue after 4 seconds if this is an ending node
	if node.IsEnd then
		local currentNPC = playerData.CurrentDialogue.NPC
		task.delay(4, function()
			-- double-check player is still in THIS dialogue (not a new one)
			if self.PlayerData[player] and self.PlayerData[player].CurrentDialogue and self.PlayerData[player].CurrentDialogue.NPC == currentNPC then
				self:EndDialogue(player)
			end
		end)
	end
end

-- handle player selecting a dialogue choice
function QuestSystem:HandleDialogueChoice(player, choiceIndex)
	local playerData = self.PlayerData[player]
	if not playerData or not playerData.CurrentDialogue then return end

	local dialogue = self.Dialogues[playerData.CurrentDialogue.DialogueId]
	local currentNode = dialogue.Nodes[playerData.CurrentDialogue.CurrentNode]
	
	if not currentNode or not currentNode.Choices then
		self:EndDialogue(player)
		return
	end

	local choice = currentNode.Choices[choiceIndex]
	if not choice then return end

	-- execute choice-specific action (eg accept quest, refuse quest, etc)
	if choice.Action then
		pcall(function() choice.Action(player, self) end)
	end

	-- navigate to next node or end dialogue
	if choice.NextNode then
		self:ProcessDialogueNode(player, choice.NextNode)
	else
		self:EndDialogue(player)
	end
end

-- close the dialogue UI and re-enable NPC interaction
function QuestSystem:EndDialogue(player)
	local playerData = self.PlayerData[player]
	if playerData and playerData.CurrentDialogue then
		local npcModel = playerData.CurrentDialogue.NPC
		local npcData = self.NPCs[npcModel]

		-- re-enable ProximityPrompt so player can talk to NPC again
		if npcData and npcData.ProximityPrompt then
			npcData.ProximityPrompt.Enabled = true
		end
		playerData.CurrentDialogue = nil
	end
	-- tell client to close dialogue UI
	ShowDialogueEvent:FireClient(player, nil)
end

--[[
	QUEST SYSTEM
	manages quest state, objectives, and completion.
	supports multiple objective types and prerequisites.
--]]

-- give a quest to a player if they meet the requirements
function QuestSystem:GiveQuest(player, questId)
	local quest = self.Quests[questId]
	local playerData = self.PlayerData[player]

	if not quest or not playerData then return false end

	-- check prerequisites - player must have completed required quests first
	for _, prereqId in ipairs(quest.Prerequisites) do
		if not table.find(playerData.CompletedQuests, prereqId) then return false end
	end

	-- cant have the same quest active twice
	if table.find(playerData.ActiveQuests, questId) then return false end
	
	-- cant repeat non-repeatable quests
	if table.find(playerData.CompletedQuests, questId) and not quest.Repeatable then return false end

	-- add quest to active list
	table.insert(playerData.ActiveQuests, questId)
	playerData.QuestProgress[questId] = {}
	
	-- initialize progress tracking for each objective
	for i, objective in ipairs(quest.Objectives) do
		playerData.QuestProgress[questId][i] = {
			Type = objective.Type, -- eg "Collect", "Kill", "TalkTo"
			Target = objective.Target, -- eg "Apple", "Goblin", "Bob"
			Required = objective.Required, -- how many needed
			Description = objective.Description,
			Current = 0,
			Completed = false
		}
	end

	self:SyncQuestsToClient(player)
	return true
end

-- update progress on a specific quest objective
function QuestSystem:UpdateObjective(player, questId, objectiveIndex, amount)
	local playerData = self.PlayerData[player]
	if not playerData or not playerData.QuestProgress[questId] then return end

	local objective = playerData.QuestProgress[questId][objectiveIndex]
	if not objective or objective.Completed then return end

	-- increment progress, clamped to required amount
	objective.Current = math.min(objective.Current + amount, objective.Required)

	if objective.Current >= objective.Required then
		objective.Completed = true
		-- check if ALL objectives are complete
		self:CheckQuestCompletion(player, questId)
	end

	self:SyncQuestsToClient(player)
end

-- check if all objectives for a quest are complete
function QuestSystem:CheckQuestCompletion(player, questId)
	local playerData = self.PlayerData[player]
	local questProgress = playerData.QuestProgress[questId]
	if not questProgress then return end

	-- if ANY objective is incomplete, dont complete quest
	for _, objective in pairs(questProgress) do
		if not objective.Completed then return end
	end
	
	-- all objectives done - complete the quest
	self:CompleteQuest(player, questId)
end

-- mark quest as complete and give rewards
function QuestSystem:CompleteQuest(player, questId)
	local quest = self.Quests[questId]
	local playerData = self.PlayerData[player]
	if not quest or not playerData then return end

	-- remove from active quests
	local index = table.find(playerData.ActiveQuests, questId)
	if index then table.remove(playerData.ActiveQuests, index) end

	-- add to completed quests (if not already there for repeatable quests)
	if not table.find(playerData.CompletedQuests, questId) then
		table.insert(playerData.CompletedQuests, questId)
	end

	-- clear progress data - no longer needed
	playerData.QuestProgress[questId] = nil
	
	-- give rewards to player
	self:GiveRewards(player, quest.Rewards)

	-- run custom completion callback if defined
	if quest.OnComplete then
		pcall(function() quest.OnComplete(player, self) end)
	end

	-- notify client with fancy completion screen
	QuestCompleteEvent:FireClient(player, {QuestName = quest.Name, Rewards = quest.Rewards})
	self:SyncQuestsToClient(player)
	self:SavePlayerData(player)
end

-- add rewards to players leaderstats
function QuestSystem:GiveRewards(player, rewards)
	local leaderstats = player:FindFirstChild("leaderstats")
	if not leaderstats then return end
	
	-- iterate through reward table (eg {Gold = 50, Experience = 100})
	for rewardType, amount in pairs(rewards) do
		local stat = leaderstats:FindFirstChild(rewardType)
		if stat then stat.Value = stat.Value + amount end
	end
end

-- send updated quest data to client for UI display
function QuestSystem:SyncQuestsToClient(player)
	local playerData = self.PlayerData[player]
	if not playerData then return end

	local questData = {}
	for _, questId in ipairs(playerData.ActiveQuests) do
		local quest = self.Quests[questId]
		local progress = playerData.QuestProgress[questId]
		if quest and progress then
			table.insert(questData, {
				Id = questId,
				Name = quest.Name,
				Description = quest.Description,
				Objectives = self:FormatObjectives(quest.Objectives, progress)
			})
		end
	end
	UpdateQuestUIEvent:FireClient(player, questData)
end

-- format objective data for client display (convert internal structure to UI-friendly format)
function QuestSystem:FormatObjectives(objectiveDefs, progress)
	local formatted = {}
	for i, objDef in ipairs(objectiveDefs) do
		local prog = progress[i]
		table.insert(formatted, {
			Description = objDef.Description,
			Current = prog.Current,
			Required = prog.Required,
			Completed = prog.Completed
		})
	end
	return formatted
end

-- called when game events happen - checks if they fulfill any quest objectives
-- this is the main hook that connects gameplay events to quest progress
function QuestSystem:TriggerQuestEvent(player, eventType, eventData)
	local playerData = self.PlayerData[player]
	if not playerData then return end

	-- loop through all active quests
	for _, questId in ipairs(playerData.ActiveQuests) do
		local quest = self.Quests[questId]
		if quest then
			-- check each objective to see if this event matches
			for i, objective in ipairs(quest.Objectives) do
				-- match on both type (eg "Kill") and target (eg "Goblin")
				if objective.Type == eventType and (not objective.Target or objective.Target == eventData) then
					self:UpdateObjective(player, questId, i, 1)
				end
			end
		end
	end
end

-- utility functions for checking quest status

function QuestSystem:HasCompletedQuest(player, questId)
	return self.PlayerData[player] and table.find(self.PlayerData[player].CompletedQuests, questId) ~= nil
end

function QuestSystem:HasActiveQuest(player, questId)
	return self.PlayerData[player] and table.find(self.PlayerData[player].ActiveQuests, questId) ~= nil
end

-- create singleton instance and return it
-- other scripts can require this module and get the same instance
local instance = QuestSystem.new()
return instance
