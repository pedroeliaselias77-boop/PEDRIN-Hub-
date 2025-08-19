-- PEDRIN Hub v1
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer
local Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local HRP = Character:WaitForChild("HumanoidRootPart")

-- GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "PEDRIN_Hub_UI"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 220, 0, 200)
MainFrame.Position = UDim2.new(0.5, -110, 0.5, -100)
MainFrame.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 30)
Title.BackgroundTransparency = 1
Title.Text = "PEDRIN Hub"
Title.Font = Enum.Font.GothamBold
Title.TextSize = 18
Title.TextColor3 = Color3.fromRGB(255,255,255)
Title.Parent = MainFrame

-- Notificação
local function notify(text)
    local notif = Instance.new("TextLabel")
    notif.Size = UDim2.new(1,0,0,20)
    notif.Position = UDim2.new(0,0,0,30 + #MainFrame:GetChildren()*22)
    notif.BackgroundTransparency = 0.3
    notif.BackgroundColor3 = Color3.fromRGB(0,150,0)
    notif.Text = text
    notif.TextColor3 = Color3.fromRGB(255,255,255)
    notif.Parent = MainFrame
    game:GetService("Debris"):AddItem(notif, 5)
end

notify("PEDRIN Hub carregado!")

-- Boost de velocidade
local speedBoost = false
local speedButton = Instance.new("TextButton")
speedButton.Size = UDim2.new(1, -20, 0, 30)
speedButton.Position = UDim2.new(0, 10, 0, 40)
speedButton.Text = "Boost Speed: OFF"
speedButton.Font = Enum.Font.Gotham
speedButton.TextSize = 14
speedButton.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
speedButton.TextColor3 = Color3.fromRGB(255,255,255)
speedButton.Parent = MainFrame

speedButton.MouseButton1Click:Connect(function()
    speedBoost = not speedBoost
    speedButton.Text = speedBoost and "Boost Speed: ON" or "Boost Speed: OFF"
end)

RunService.Heartbeat:Connect(function()
    if speedBoost then
        Humanoid.WalkSpeed = 60
    else
        Humanoid.WalkSpeed = 16
    end
end)

-- Godmode
local godmode = true
RunService.Heartbeat:Connect(function()
    if godmode then
        Humanoid.Health = Humanoid.MaxHealth
    end
end)

-- Exemplo de ESP simples para inimigos
local function createESP(target)
    if not target or not target:FindFirstChild("Head") then return end
    local box = Instance.new("BoxHandleAdornment")
    box.Adornee = target:FindFirstChild("HumanoidRootPart")
    box.Size = target.HumanoidRootPart.Size + Vector3.new(0.5,0.5,0.5)
    box.Color3 = Color3.fromRGB(0,255,0)
    box.Transparency = 0.5
    box.AlwaysOnTop = true
    box.Parent = target
end

Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function(c)
        createESP(c)
    end)
end)

for _, p in ipairs(Players:GetPlayers()) do
    if p ~= LocalPlayer and p.Character then
        createESP(p.Character)
    end
end
