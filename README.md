local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local lp = Players.LocalPlayer
local char = lp.Character or lp.CharacterAdded:Wait()
local hrp = char:WaitForChild("HumanoidRootPart")

local InvRemote = ReplicatedStorage.Modules.InvRemotes.InvRequest

local BASE_CFRAME = CFrame.new(-495.50, 4.78, -46.60)
local TOOL_NAME = "Botijão de Gás"
local PLAYER_NAME = lp.Name

local guiParent = gethui and gethui() or game.CoreGui

local gui = Instance.new("ScreenGui", guiParent)
gui.Name = "BotijaoFarmUI"

local btn = Instance.new("TextButton", gui)
btn.Size = UDim2.new(0, 185, 0, 45)
btn.Position = UDim2.new(0.05, 0, 0.55, 0)
btn.Text = "⛽ FARM: OFF"
btn.Font = Enum.Font.GothamBold
btn.TextSize = 14
btn.TextColor3 = Color3.new(1,1,1)
btn.BackgroundColor3 = Color3.fromRGB(35,35,35)
btn.Active = true
btn.Draggable = true
Instance.new("UICorner", btn).CornerRadius = UDim.new(0,10)

local farming = false

local function toolExists()
	if char:FindFirstChild(TOOL_NAME) then return true end
	if lp.Backpack:FindFirstChild(TOOL_NAME) then return true end
	return false
end

local function equipTool()
	local tool = lp.Backpack:FindFirstChild(TOOL_NAME)
	if tool then
		tool.Parent = char
	end
end

local function getClosestPrompt()
	local closest, dist = nil, math.huge
	for _, v in ipairs(workspace:GetDescendants()) do
		if v:IsA("ProximityPrompt") and v.Enabled then
			local p = v.Parent
			if p and p:IsA("BasePart") then
				local d = (hrp.Position - p.Position).Magnitude
				if d < dist then
					dist = d
					closest = v
				end
			end
		end
	end
	return closest
end

local function findPromptByText(text)
	for _, v in ipairs(workspace:GetDescendants()) do
		if v:IsA("ProximityPrompt") then
			if v.ObjectText == text or v.ActionText == text then
				return v
			end
		end
	end
end

local function botijaoExiste()
	local playerFolder = workspace:FindFirstChild(PLAYER_NAME)
	if not playerFolder then return false end
	return playerFolder:FindFirstChild("Botijão de Gás") ~= nil
end

task.spawn(function()
	while true do
		if farming then
			hrp.CFrame = BASE_CFRAME
			task.wait(0.25)

			local startPrompt = getClosestPrompt()
			if startPrompt and fireproximityprompt then
				fireproximityprompt(startPrompt)
			end

			task.wait(0.25)

			pcall(function()
				InvRemote:InvokeServer("janemseimais", TOOL_NAME)
			end)

			task.wait(0.25)

			if toolExists() then
				equipTool()
			end

			task.wait(0.15)

			local entregaPrompt = findPromptByText("Entregar Botijão")
			if entregaPrompt and entregaPrompt.Parent:IsA("BasePart") then
				hrp.CFrame = entregaPrompt.Parent.CFrame * CFrame.new(0,0,-2)
				task.wait(0.15)

				while farming and botijaoExiste() do
					if not char:FindFirstChild(TOOL_NAME) then
						equipTool()
					end
					fireproximityprompt(entregaPrompt)
					task.wait(0.05)
				end
			end

			task.wait(0.1)
			hrp.CFrame = BASE_CFRAME
			task.wait(0.25)
		else
			task.wait(0.25)
		end
	end
end)

btn.MouseButton1Click:Connect(function()
	farming = not farming
	btn.Text = farming and "⛽ FARM: ON" or "⛽ FARM: OFF"
	btn.BackgroundColor3 = farming and Color3.fromRGB(0,140,0) or Color3.fromRGB(35,35,35)
end)
