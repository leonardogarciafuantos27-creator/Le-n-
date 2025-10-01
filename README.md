local player = game.Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "LeonHub"
gui.Parent = player:WaitForChild("PlayerGui")

-- Frame principal
local frame = Instance.new("Frame")
frame.Parent = gui
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.Position = UDim2.new(0.05, 0, 0.2, 0)
frame.Size = UDim2.new(0, 220, 0, 240)

local UICorner = Instance.new("UICorner", frame)

-- Título
local title = Instance.new("TextLabel")
title.Parent = frame
title.Text = "León"
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundTransparency = 1
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.SourceSansBold
title.TextSize = 28

-- Variables
local savedCFrame = nil
local noclip = false

-- Función para crear botones
local function CreateButton(txt, posY)
	local button = Instance.new("TextButton")
	button.Parent = frame
	button.Text = txt
	button.Size = UDim2.new(0, 180, 0, 40)
	button.Position = UDim2.new(0, 20, 0, posY)
	button.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
	button.TextColor3 = Color3.fromRGB(255, 255, 255)
	button.Font = Enum.Font.SourceSansBold
	button.TextSize = 20
	local corner = Instance.new("UICorner", button)
	return button
end

-- Crear botones
local TPBtn = CreateButton("TP (Guardar)", 50)
local TP2Btn = CreateButton("TP2 (Ir)", 100)
local TRASBtn = CreateButton("TRAS (Noclip)", 150)

-- Funciones de los botones
TPBtn.MouseButton1Click:Connect(function()
	local char = player.Character or player.CharacterAdded:Wait()
	if char and char:FindFirstChild("HumanoidRootPart") then
		savedCFrame = char.HumanoidRootPart.CFrame
		warn("Ubicación guardada.")
	end
end)

TP2Btn.MouseButton1Click:Connect(function()
	local char = player.Character or player.CharacterAdded:Wait()
	if char and char:FindFirstChild("HumanoidRootPart") and savedCFrame then
		char.HumanoidRootPart.CFrame = savedCFrame
		warn("Teletransportado.")
	end
end)

TRASBtn.MouseButton1Click:Connect(function()
	noclip = not noclip
	if noclip then
		warn("Noclip activado.")
	else
		warn("Noclip desactivado.")
	end
end)

-- Loop de noclip
game:GetService("RunService").Stepped:Connect(function()
	if noclip and player.Character then
		for _, part in pairs(player.Character:GetDescendants()) do
			if part:IsA("BasePart") then
				part.CanCollide = false
			end
		end
	end
end)
