local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local oldGui = PlayerGui:FindFirstChild("AntiFlingOnly")
if oldGui then
    oldGui:Destroy()
end

local enabled = true
local savedCollision = {}

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "AntiFlingOnly"
ScreenGui.ResetOnSpawn = false
ScreenGui.DisplayOrder = 999
ScreenGui.Parent = PlayerGui

local Button = Instance.new("TextButton")
Button.Size = UDim2.new(0, 160, 0, 45)
Button.Position = UDim2.new(0, 20, 0.5, -22)
Button.BackgroundColor3 = Color3.fromRGB(0, 170, 80)
Button.TextColor3 = Color3.fromRGB(255, 255, 255)
Button.TextSize = 18
Button.Font = Enum.Font.GothamBold
Button.Text = "Anti-Fling: ON"
Button.Parent = ScreenGui

local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 8)
Corner.Parent = Button

local function updateButton()
    if enabled then
        Button.Text = "Anti-Fling: ON"
        Button.BackgroundColor3 = Color3.fromRGB(0, 170, 80)
    else
        Button.Text = "Anti-Fling: OFF"
        Button.BackgroundColor3 = Color3.fromRGB(170, 50, 50)
    end
end

Button.Activated:Connect(function()
    enabled = not enabled

    if not enabled then
        for part, originalValue in pairs(savedCollision) do
            if part and part.Parent then
                part.CanCollide = originalValue
            end
        end

        savedCollision = {}
    end

    updateButton()
end)

RunService.Heartbeat:Connect(function()
    if not enabled then
        return
    end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            for _, object in ipairs(player.Character:GetDescendants()) do
                if object:IsA("BasePart") then
                    if savedCollision[object] == nil then
                        savedCollision[object] = object.CanCollide
                    end

                    object.CanCollide = false
                    object.AssemblyLinearVelocity = Vector3.zero
                    object.AssemblyAngularVelocity = Vector3.zero
                end
            end
        end
    end
end)

updateButton()
