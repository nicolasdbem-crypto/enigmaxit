# enigmaxit2local aimbot, wallhack, esp = false, false, false

local function toggle_aimbot()
    aimbot = not aimbot
    print("Aimbot toggled: " .. tostring(aimbot))
end

local function toggle_wallhack()
    wallhack = not wallhack
    print("Wallhack toggled: " .. tostring(wallhack))
end

local function toggle_esp()
    esp = not esp
    print("ESP toggled: " .. tostring(esp))
end

local function on_key_pressed(key)
    if key == Keys.F5 then
        toggle_aimbot()
        toggle_wallhack()
        toggle_esp()
    end
end

local function draw_esp(player)
    local head = player:FindFirstChild("Head")
    local target_position = head.Position

    local view = workspace.CurrentCamera:ComputeScreenpoints(target_position)
    local screen_x, screen_y = view[1], view[2]

    if esp then
        local guis = player:FindFirstChild("PlayerGui")
        local screen_gui = Instance.new("TextLabel")
        screen_gui.Text = player.Name
        screen_gui.TextColor3 = Color3.new(1, 0, 0)
        screen_gui.TextSize = 24
        screen_gui.BackgroundTransparency = 1
        screen_gui.Size = UDim2.new(1, 0, 1, 0)
        screen_gui.TextStrokeTransparency = 0.5
        screen_gui.TextStrokeColor3 = Color3.new(0, 0, 0)
        screen_gui.TextXAlignment = Enum.TextXAlignment.Left
        screen_gui.TextYAlignment = Enum.TextYAlignment.Top
        screen_gui.Text = " Enemy Name"
        screen_ gui.Position = UDim2.new(0, screen_x - 100, 0, screen_y - 25)
        guis:Insert(screen_ gui)
    end
end

local function on_player_entered_game(player)
    player.CharacterAdded:Connect(function(character)
        character.ChildAdded:Connect(function(child)
            if child.Name == "Head" then
                child:Observe("Name", function(value)
                    draw_esp(player)
                end)
            end
        end)
    end)
end

local function on_player_removed_from_game(player)
    local guis = player:FindFirstChild("PlayerGui")
    if guis then
        for _, gui in ipairs(guis:GetChildren()) do
            if gui.ClassName == "TextLabel" then
                gui:Destroy()
            end
        end
    end
end

local function find_targets()
    local targets = {}
    for _, player in ipairs(game.Players:GetPlayers()) do
        if player ~= game.Players.LocalPlayer and player.Character then
            local head = player.Character:FindFirstChild("Head")
            if head then
                targets[player] = head
            end
        end
    end
    return targets
end

local function on_key_down(key)
    if key == Keys.F5 then
        local targets = find_targets()
        if aimbot then
            local view = workspace.CurrentCamera:WorldToScreenPoint(players.LocalPlayer.Character.Head.Position)
            local closest_target = nil
            local shortest_distance = math.huge
            for player, head in pairs(targets) do
                local screen_head = workspace.CurrentCamera:WorldToScreenPoint(head.Position)
                local distance = (screen_head.X - view.X)^2 + (screen_head.Y - view.Y)^2
                if distance < shortest_distance then
                    closest_target = player
                    shortest_distance = distance
                end
            end
            if closest_target then
                players.LocalPlayer.CameraMode = Enum.CameraMode.BehindShoulder
                players.LocalPlayer.Character.HumanoidRootPart.CFrame = closest_target.Character.HumanoidRootPart.CFrame
            end
        end
    end
end

spawn(function()
    workspace.CurrentCamera.KeyDown:Connect(on_key_down)
    workspace.CurrentCamera.KeyPressed:Connect(on_key_pressed)

    game.Players.PlayerRemoving:Connect(on_player_removed_from_game)
    game.Players.PlayerAdded:Connect(on_player_entered_game)
end)
