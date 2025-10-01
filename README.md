local player = game.Players.LocalPlayer

-- Crear GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "LeonHub"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Variable para guardar posición
local savedPosition = nil

-- Función para crear botones
local function createButton(name, yPosition)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Text = name
    button.Size = UDim2.new(0, 150, 0, 50)
    button.Position = UDim2.new(0, 50, 0, yPosition)
    button.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.Parent = screenGui
    return button
end

-- Crear botones
local tpButton = createButton("TP", 50)
local tp2Button = createButton("TP2", 120)
local trasButton = createButton("Tras", 190)

-- Funciones de los botones
tpButton.MouseButton1Click:Connect(function()
    if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        savedPosition = player.Character.HumanoidRootPart.Position
        print("Ubicación guardada: ", savedPosition)
    end
end)

tp2Button.MouseButton1Click:Connect(function()
    if savedPosition and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        player.Character.HumanoidRootPart.CFrame = CFrame.new(savedPosition)
        print("Teletransportado a la ubicación guardada.")
    else
        print("No hay ubicación guardada.")
    end
end)

trasButton.MouseButton1Click:Connect(function()
    if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = player.Character.HumanoidRootPart
        hrp.CanCollide = false
        hrp.CFrame = hrp.CFrame + hrp.CFrame.LookVector * 5
        wait(0.5)
        hrp.CanCollide = true
    end
end)
]])()
