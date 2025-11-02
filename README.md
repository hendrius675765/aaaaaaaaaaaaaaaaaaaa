-- AWOL Player List - Teleport & View (Toggle with J, exit View with K)
-- Features:
--  - Press J to open/close the panel
--  - Lists all players on the server
--  - Teleport button (teleports you to selected player)
--  - View button (spectate selected player). Press K to stop spectating.
--  - Text color set to pure white (including Teleport and View buttons)
-- Usage: place in a LocalScript in StarterGui (Studio) or run with a compatible executor.
-- Note: Use responsibly.

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
if not LocalPlayer then return end

-- UI config (pure white text as requested)
local UI_NAME = "AWOL_PlayerList_TeleportView_Toggle"
local THEME = {
    BG = Color3.fromRGB(29,31,33),
    PANEL = Color3.fromRGB(22,24,26),
    ACCENT = Color3.fromRGB(12,140,255),
    TEXT = Color3.fromRGB(255,255,255), -- white text
    BUTTON = Color3.fromRGB(35,37,39)
}

-- State
local state = {
    spectating = nil,
    originalCamera = {
        subject = nil,
        cameraType = nil,
        fov = nil
    },
    panelOpen = false,
    connections = {} -- to store PlayerAdded/Removing connections for cleanup
}

-- Helpers
local function GetRootPartOfPlayer(pl)
    if not pl or not pl.Character then return nil end
    local char = pl.Character
    return char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso")
end

local function safeParentGui(gui)
    local parent = nil
    pcall(function()
        if syn and syn.protect_gui then
            parent = game:GetService("CoreGui")
        end
    end)
    parent = parent or LocalPlayer:WaitForChild("PlayerGui")
    gui.Parent = parent
end

-- Dragging utility
local function makeDraggable(frame)
    local dragging, dragInput, dragStart, startPos
    local function update(input)
        local delta = input.Position - dragStart
        frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
    frame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            dragStart = input.Position
            startPos = frame.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                end
            end)
        end
    end)
    frame.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement then
            dragInput = input
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            update(input)
        end
    end)
end

-- GUI builder (returns table with references)
local function buildPanel()
    -- destroy existing if any
    pcall(function()
        local existing = game:GetService("CoreGui"):FindFirstChild(UI_NAME)
        if existing then existing:Destroy() end
    end)

    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = UI_NAME
    screenGui.ResetOnSpawn = false
    safeParentGui(screenGui)

    local main = Instance.new("Frame", screenGui)
    main.Name = "Main"
    main.Size = UDim2.new(0, 420, 0, 360)
    main.Position = UDim2.new(0.5, -210, 0.5, -180)
    main.BackgroundColor3 = THEME.PANEL
    main.BorderSizePixel = 0
    local uic = Instance.new("UICorner", main)
    uic.CornerRadius = UDim.new(0,8)

    -- Header
    local header = Instance.new("Frame", main)
    header.Size = UDim2.new(1,0,0,34)
    header.Position = UDim2.new(0,0,0,0)
    header.BackgroundColor3 = THEME.BUTTON
    local title = Instance.new("TextLabel", header)
    title.Text = "AWOL - Player List"
    title.BackgroundTransparency = 1
    title.TextColor3 = THEME.TEXT
    title.Font = Enum.Font.SourceSansBold
    title.TextSize = 16
    title.Position = UDim2.new(0,12,0,0)
    title.Size = UDim2.new(1,-24,1,0)
    title.TextXAlignment = Enum.TextXAlignment.Left

    local hint = Instance.new("TextLabel", header)
    hint.Text = "J: abrir/fechar  •  K: sair do View"
    hint.BackgroundTransparency = 1
    hint.TextColor3 = THEME.TEXT
    hint.Font = Enum.Font.SourceSans
    hint.TextSize = 12
    hint.Position = UDim2.new(1,-200,0,0)
    hint.Size = UDim2.new(0,190,1,0)
    hint.TextXAlignment = Enum.TextXAlignment.Right

    -- Body
    local body = Instance.new("Frame", main)
    body.Position = UDim2.new(0,12,0,46)
    body.Size = UDim2.new(1,-24,1,-58)
    body.BackgroundTransparency = 1

    local lbl = Instance.new("TextLabel", body)
    lbl.Text = "Players on server:"
    lbl.BackgroundTransparency = 1
    lbl.TextColor3 = THEME.TEXT
    lbl.Font = Enum.Font.SourceSans
    lbl.TextSize = 14
    lbl.Position = UDim2.new(0,0,0,0)
    lbl.Size = UDim2.new(1,0,0,20)
    lbl.TextXAlignment = Enum.TextXAlignment.Left

    local list = Instance.new("ScrollingFrame", body)
    list.Position = UDim2.new(0,0,0,28)
    list.Size = UDim2.new(1,0,1,-28)
    list.BackgroundTransparency = 1
    list.ScrollBarThickness = 6
    list.CanvasSize = UDim2.new(0,0,0,0)
    local layout = Instance.new("UIListLayout", list)
    layout.Padding = UDim.new(0,6)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Name = "PlayerListLayout" -- for CanvasSize calculations

    makeDraggable(main)

    return {
        Gui = screenGui,
        Main = main,
        List = list
    }
end

-- Camera save/restore and spectate
local function saveOriginalCamera()
    local cam = workspace.CurrentCamera
    if cam and not state.originalCamera.subject then
        state.originalCamera.subject = cam.CameraSubject
        state.originalCamera.cameraType = cam.CameraType
        state.originalCamera.fov = cam.FieldOfView
    end
end

local function startSpectate(targetPlayer)
    if not targetPlayer or not targetPlayer.Character then return end
    local cam = workspace.CurrentCamera
    if not cam then return end
    saveOriginalCamera()
    local hum = targetPlayer.Character:FindFirstChildOfClass("Humanoid")
    if hum then
        pcall(function()
            cam.CameraSubject = hum
            cam.CameraType = Enum.CameraType.Custom
        end)
        state.spectating = targetPlayer
    end
end

local function stopSpectate()
    local cam = workspace.CurrentCamera
    if not cam then return end
    if state.originalCamera.subject then
        pcall(function()
            cam.CameraSubject = state.originalCamera.subject
            cam.CameraType = state.originalCamera.cameraType or Enum.CameraType.Custom
            cam.FieldOfView = state.originalCamera.fov or cam.FieldOfView
        end)
    end
    state.spectating = nil
    -- clear saved camera so next spectate re-saves fresh original
    state.originalCamera.subject = nil
    state.originalCamera.cameraType = nil
    state.originalCamera.fov = nil
end

local function teleportTo(targetPlayer)
    if not targetPlayer or not targetPlayer.Character then return end
    local trg = GetRootPartOfPlayer(targetPlayer)
    local meRoot = GetRootPartOfPlayer(LocalPlayer)
    if trg and meRoot then
        pcall(function()
            meRoot.CFrame = trg.CFrame + Vector3.new(0, 3, 0)
        end)
    end
end

-- Build & manage the list entries
local panelRef = nil -- will hold the panel UI refs after opening

local function rebuildList()
    if not panelRef then return end
    local playersFrame = panelRef.List
    if not playersFrame then return end

    -- destroy previous children except UIListLayout
    for _,child in ipairs(playersFrame:GetChildren()) do
        if not child:IsA("UIListLayout") then
            pcall(function() child:Destroy() end)
        end
    end

    for _,pl in ipairs(Players:GetPlayers()) do
        local entry = Instance.new("Frame", playersFrame)
        entry.Size = UDim2.new(1,0,0,40)
        entry.BackgroundTransparency = 1

        local nameLbl = Instance.new("TextLabel", entry)
        nameLbl.Size = UDim2.new(0.6, 0, 1, 0)
        nameLbl.Position = UDim2.new(0,4,0,0)
        nameLbl.BackgroundTransparency = 1
        nameLbl.Text = pl.Name
        nameLbl.TextColor3 = THEME.TEXT
        nameLbl.Font = Enum.Font.SourceSans
        nameLbl.TextSize = 14
        nameLbl.TextXAlignment = Enum.TextXAlignment.Left

        -- Teleport button
        local tpBtn = Instance.new("TextButton", entry)
        tpBtn.Size = UDim2.new(0,70,0,28)
        tpBtn.Position = UDim2.new(1,-76,0,6)
        tpBtn.AnchorPoint = Vector2.new(1,0)
        tpBtn.Text = "Teleport"
        tpBtn.TextColor3 = THEME.TEXT -- ensure white text
        tpBtn.Font = Enum.Font.SourceSansBold
        tpBtn.TextSize = 12
        tpBtn.BackgroundColor3 = THEME.BUTTON
        local tpCorner = Instance.new("UICorner", tpBtn)
        tpCorner.CornerRadius = UDim.new(0,6)

        tpBtn.MouseButton1Click:Connect(function()
            teleportTo(pl)
        end)

        -- View (spectate) button
        local viewBtn = Instance.new("TextButton", entry)
        viewBtn.Size = UDim2.new(0,70,0,28)
        viewBtn.Position = UDim2.new(1,-156,0,6)
        viewBtn.AnchorPoint = Vector2.new(1,0)
        viewBtn.Text = "View"
        viewBtn.TextColor3 = THEME.TEXT -- ensure white text
        viewBtn.Font = Enum.Font.SourceSansBold
        viewBtn.TextSize = 12
        viewBtn.BackgroundColor3 = THEME.BUTTON
        local viewCorner = Instance.new("UICorner", viewBtn)
        viewCorner.CornerRadius = UDim.new(0,6)

        viewBtn.MouseButton1Click:Connect(function()
            if state.spectating == pl then
                stopSpectate()
            else
                startSpectate(pl)
            end
            -- rebuild to update UI state
            rebuildList()
        end)

        -- Highlight if spectating this player
        if state.spectating == pl then
            nameLbl.TextColor3 = THEME.ACCENT
            viewBtn.Text = "Stop"
            viewBtn.BackgroundColor3 = Color3.fromRGB(80,80,80)
            viewBtn.TextColor3 = THEME.TEXT -- keep white when showing Stop
        end
    end

    -- update canvas size
    local listLayout = playersFrame:FindFirstChild("PlayerListLayout")
    if listLayout then
        playersFrame.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y + 8)
    else
        playersFrame.CanvasSize = UDim2.new(0,0,0,0)
    end
end

-- Open panel: build UI, connect events
local playerAddedConn, playerRemovingConn
local function openPanel()
    if state.panelOpen then return end
    panelRef = buildPanel()
    state.panelOpen = true

    -- build initial list
    rebuildList()

    -- connect player add/remove to refresh
    playerAddedConn = Players.PlayerAdded:Connect(function()
        wait(0.08)
        rebuildList()
    end)
    playerRemovingConn = Players.PlayerRemoving:Connect(function()
        wait(0.08)
        -- if the player we were spectating left, stop spectate
        if state.spectating and not state.spectating.Parent then
            stopSpectate()
        end
        rebuildList()
    end)

    -- store connections for cleanup
    state.connections.playerAddedConn = playerAddedConn
    state.connections.playerRemovingConn = playerRemovingConn
end

-- Close panel: destroy UI, cleanup, restore camera
local function closePanel()
    if not state.panelOpen then return end
    -- stop spectating (restore camera) when closing
    stopSpectate()

    -- disconnect listeners
    if state.connections.playerAddedConn then
        pcall(function() state.connections.playerAddedConn:Disconnect() end)
        state.connections.playerAddedConn = nil
    end
    if state.connections.playerRemovingConn then
        pcall(function() state.connections.playerRemovingConn:Disconnect() end)
        state.connections.playerRemovingConn = nil
    end

    -- destroy GUI
    pcall(function()
        local g = game:GetService("CoreGui"):FindFirstChild(UI_NAME) or LocalPlayer:FindFirstChild(UI_NAME) or LocalPlayer:WaitForChild("PlayerGui"):FindFirstChild(UI_NAME)
        if g then g:Destroy() end
    end)

    panelRef = nil
    state.panelOpen = false
end

-- Toggle panel with J and stop spectate with K
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.J then
        if state.panelOpen then
            closePanel()
        else
            openPanel()
        end
    elseif input.KeyCode == Enum.KeyCode.K then
        -- stop spectate when pressing K
        if state.spectating then
            stopSpectate()
            -- update UI if open
            if state.panelOpen then
                rebuildList()
            end
        end
    end
end)

-- Safety: if spectating player leaves or you respawn, stop spectate and rebuild list
Players.PlayerRemoving:Connect(function(pl)
    if state.spectating == pl then
        stopSpectate()
    end
    if state.panelOpen then
        rebuildList()
    end
end)

LocalPlayer.CharacterAdded:Connect(function()
    -- when you respawn, stop spectate (you are now in a new character)
    if state.spectating then
        stopSpectate()
    end
    if state.panelOpen then
        rebuildList()
    end
end)

-- Optionally open immediately (commented). Currently panel closed by default.
-- openPanel()

print("Script loaded. Press J to open/close the player list. Press K to exit View (spectate).")
