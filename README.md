-- SHIELD HACKER LỎ V6 - ALL CLIENT TROLL + SHIELD RIÊNG (UP VÀO GITHUB CỦA MÀY)
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Debris = game:GetService("Debris")
local Workspace = game:GetService("Workspace")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local char, root, hum

local shieldEnabled = false
local shieldPart = nil
local repelConn = nil
local shieldSize = Vector3.new(15,15,15)
local shieldColor = Color3.fromRGB(0,255,255)
local repelForce = 60

-- ALL CLIENT TROLL: Cả server thấy chữ + rung + sound
local function trollAllClients()
	for _, plr in pairs(Players:GetPlayers()) do
		spawn(function()
			local gui = Instance.new("ScreenGui", plr:WaitForChild("PlayerGui"))
			gui.ResetOnSpawn = false
			gui.DisplayOrder = 999
			local text = Instance.new("TextLabel")
			text.Size = UDim2.new(1,0,0.4,0)
			text.Position = UDim2.new(0,0,0.3,0)
			text.BackgroundTransparency = 1
			text.Text = "Chúc mừng\nĐã kích hoạt script của hacker lỏ"
			text.TextColor3 = Color3.fromRGB(255, 0, 255)
			text.TextStrokeTransparency = 0
			text.TextStrokeColor3 = Color3.new(0,0,0)
			text.Font = Enum.Font.GothamBlack
			text.TextScaled = true
			text.Parent = gui

			-- Sound hackerman (nếu plr có thể nghe)
			local sound = Instance.new("Sound")
			sound.SoundId = "rbxassetid://131961136"
			sound.Volume = 2
			sound.Parent = gui
			sound:Play()

			-- Rung màn hình
			spawn(function()
				for i = 1,40 do
					text.Position = UDim2.new(math.random(-15,15)/500, 0, 0.3 + math.random(-15,15)/500, 0)
					wait(0.04)
				end
			end)

			-- Mất dần
			delay(5, function()
				TweenService:Create(text, TweenInfo.new(1.2, Enum.EasingStyle.Quad), {TextTransparency = 1, TextStrokeTransparency = 1}):Play()
				wait(1.2)
				gui:Destroy()
			end)
		end)
	end
end

-- UI Nút cho riêng mày
local gui = Instance.new("ScreenGui", player.PlayerGui)
gui.ResetOnSpawn = false
local btn = Instance.new("TextButton")
btn.Size = UDim2.new(0,50,0,50)
btn.Position = UDim2.new(0,10,1,-90)
btn.BackgroundColor3 = Color3.fromRGB(30,30,30)
btn.Text = "🛡️ OFF"
btn.TextColor3 = Color3.new(1,1,1)
btn.TextScaled = true
btn.Parent = gui

-- Tạo shield
local function createShield()
	if shieldPart then shieldPart:Destroy() end
	if not root then return end
	local p = Instance.new("Part")
	p.Name = "HackerLoShield"
	p.Size = shieldSize
	p.CFrame = root.CFrame
	p.Anchored = true
	p.CanCollide = false
	p.CanTouch = false
	p.Transparency = 0.4
	p.Material = Enum.Material.ForceField
	p.Color = shieldColor
	p.Parent = Workspace
	shieldPart = p
end

local function updateShield()
	if shieldPart and root then
		shieldPart.CFrame = root.CFrame
	end
end

local function repelNearby()
	if not root then return end
	for _, part in Workspace:GetPartBoundsInRadius(root.Position, shieldSize.X/2 + 5) do
		if part:IsA("BasePart") and not part.Anchored and not part:IsDescendantOf(char) then
			local plr = Players:GetPlayerFromCharacter(part.Parent)
			if plr then continue end
			local dir = (part.Position - root.Position).Unit
			local bv = Instance.new("BodyVelocity")
			bv.Velocity = dir * repelForce
			bv.MaxForce = Vector3.new(1e5,1e5,1e5)
			bv.P = 3000
			bv.Parent = part
			Debris:AddItem(bv, 0.15)
		end
	end
end

local function toggle()
	shieldEnabled = not shieldEnabled
	if shieldEnabled then
		createShield()
		repelConn = RunService.Heartbeat:Connect(function()
			updateShield()
			repelNearby()
		end)
		btn.Text = "🛡️ ON"
		btn.BackgroundColor3 = Color3.fromRGB(0,255,100)
	else
		btn.Text = "🛡️ OFF"
		btn.BackgroundColor3 = Color3.fromRGB(30,30,30)
		if repelConn then repelConn:Disconnect() repelConn = nil end
		if shieldPart then shieldPart:Destroy() shieldPart = nil end
	end
end

btn.MouseButton1Click:Connect(toggle)

-- Character handler
local function onCharacterAdded(c)
	char = c
	root = c:WaitForChild("HumanoidRootPart")
	hum = c:WaitForChild("Humanoid")
	if shieldEnabled then createShield() end
	hum.Died:Connect(function() if shieldEnabled then toggle() end end)
end

player.CharacterAdded:Connect(onCharacterAdded)
if player.Character then onCharacterAdded(player.Character) end

-- Chạy troll all client ngay khi inject
trollAllClients()
