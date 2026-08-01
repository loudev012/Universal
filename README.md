local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local joueurLocal = Players.LocalPlayer

-- ============================================================================
-- 1. CRÉATION AUTOMATIQUE DE L'INTERFACE
-- ============================================================================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CheatMenuGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = joueurLocal:WaitForChild("PlayerGui")

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
mainFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
mainFrame.Size = UDim2.new(0, 300, 0, 360)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
mainFrame.BorderSizePixel = 0
mainFrame.Visible = false
mainFrame.Parent = screenGui

local cornerFrame = Instance.new("UICorner")
cornerFrame.CornerRadius = UDim.new(0, 12)
cornerFrame.Parent = mainFrame

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, 0, 0, 45)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "MENU [LEFT ALT]"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextSize = 18
titleLabel.Font = Enum.Font.FredokaOne
titleLabel.Parent = mainFrame

local closeButton = Instance.new("TextButton")
closeButton.Size = UDim2.new(0, 30, 0, 30)
closeButton.Position = UDim2.new(1, -38, 0, 8)
closeButton.BackgroundColor3 = Color3.fromRGB(231, 76, 60)
closeButton.Text = "X"
closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
closeButton.TextSize = 16
closeButton.Font = Enum.Font.FredokaOne
closeButton.Parent = mainFrame

local cornerClose = Instance.new("UICorner")
cornerClose.CornerRadius = UDim.new(0, 8)
cornerClose.Parent = closeButton

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 12)
listLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
listLayout.VerticalAlignment = Enum.VerticalAlignment.Center
listLayout.Parent = mainFrame

local function CreerBouton(nomOption)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 250, 0, 45)
	btn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
	btn.Text = nomOption .. " : INACTIF"
	btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	btn.TextSize = 16
	btn.Font = Enum.Font.FredokaOne
	btn.Parent = mainFrame

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 8)
	corner.Parent = btn

	return btn
end

local flyBtn = CreerBouton("FLY")
local noclipBtn = CreerBouton("NOCLIP")
local speedBtn = CreerBouton("SPEED BOOST")
local jumpBtn = CreerBouton("JUMP POWER")

-- ============================================================================
-- 2. FONCTIONS DE VOL (FLY)
-- ============================================================================
local flyActive = false
local connexionVol = nil
local bBodyGyro = nil
local bBodyVelocity = nil

local function GererAnimations(character, bloquer)
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	if humanoid then
		if bloquer then
			humanoid:ChangeState(Enum.HumanoidStateType.Physics)
			local animator = humanoid:FindFirstChildOfClass("Animator")
			if animator then
				for _, track in pairs(animator:GetPlayingAnimationTracks()) do track:Stop() end
			end
		else
			humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
		end
	end
end

local function DemarrerVol()
	local char = joueurLocal.Character
	if not char then return end
	local rootPart = char:FindFirstChild("HumanoidRootPart")
	local camera = workspace.CurrentCamera
	if not rootPart or not camera then return end

	bBodyGyro = Instance.new("BodyGyro")
	bBodyGyro.P = 9e4
	bBodyGyro.maxTorque = Vector3.new(9e5, 9e5, 9e5)
	bBodyGyro.cframe = rootPart.CFrame
	bBodyGyro.Parent = rootPart

	bBodyVelocity = Instance.new("BodyVelocity")
	bBodyVelocity.velocity = Vector3.new(0, 0.1, 0)
	bBodyVelocity.maxForce = Vector3.new(9e5, 9e5, 9e5)
	bBodyVelocity.Parent = rootPart

	GererAnimations(char, true)

	connexionVol = RunService.RenderStepped:Connect(function()
		local c = joueurLocal.Character
		if c and c:FindFirstChild("HumanoidRootPart") and flyActive then
			GererAnimations(c, true)
			local direction = Vector3.new(0, 0, 0)
			local vitesse = 60

			if UserInputService:IsKeyDown(Enum.KeyCode.Z) or UserInputService:IsKeyDown(Enum.KeyCode.W) or UserInputService:IsKeyDown(Enum.KeyCode.Up) then
				direction = direction + camera.CFrame.LookVector
			end
			if UserInputService:IsKeyDown(Enum.KeyCode.S) or UserInputService:IsKeyDown(Enum.KeyCode.Down) then
				direction = direction - camera.CFrame.LookVector
			end
			if UserInputService:IsKeyDown(Enum.KeyCode.D) or UserInputService:IsKeyDown(Enum.KeyCode.Right) then
				direction = direction + camera.CFrame.RightVector
			end
			if UserInputService:IsKeyDown(Enum.KeyCode.Q) or UserInputService:IsKeyDown(Enum.KeyCode.A) or UserInputService:IsKeyDown(Enum.KeyCode.Left) then
				direction = direction - camera.CFrame.RightVector
			end
			if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
				direction = direction + Vector3.new(0, 1, 0)
			end
			if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
				direction = direction - Vector3.new(0, 1, 0)
			end

			bBodyGyro.cframe = camera.CFrame
			if direction.Magnitude > 0 then
				bBodyVelocity.velocity = direction.Unit * vitesse
			else
				bBodyVelocity.velocity = Vector3.new(0, 0, 0)
			end
		end
	end)
end

local function ArreterVol()
	if connexionVol then connexionVol:Disconnect() end
	if bBodyGyro then bBodyGyro:Destroy() end
	if bBodyVelocity then bBodyVelocity:Destroy() end
	if joueurLocal.Character then GererAnimations(joueurLocal.Character, false) end
end

flyBtn.MouseButton1Click:Connect(function()
	flyActive = not flyActive
	if flyActive then
		flyBtn.BackgroundColor3 = Color3.fromRGB(46, 204, 113)
		flyBtn.Text = "FLY : ACTIF"
		DemarrerVol()
	else
		flyBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
		flyBtn.Text = "FLY : INACTIF"
		ArreterVol()
	end
end)

-- ============================================================================
-- 3. NOCLIP (TRAVERSER LES MURS)
-- ============================================================================
local noclipActive = false
local connexionNoclip = nil

noclipBtn.MouseButton1Click:Connect(function()
	noclipActive = not noclipActive
	if noclipActive then
		noclipBtn.BackgroundColor3 = Color3.fromRGB(46, 204, 113)
		noclipBtn.Text = "NOCLIP : ACTIF"
		connexionNoclip = RunService.Stepped:Connect(function()
			local char = joueurLocal.Character
			if char then
				for _, part in pairs(char:GetChildren()) do
					if part:IsA("BasePart") then part.CanCollide = false end
				end
			end
		end)
	else
		noclipBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
		noclipBtn.Text = "NOCLIP : INACTIF"
		if connexionNoclip then connexionNoclip:Disconnect() end
	end
end)

-- ============================================================================
-- 4. SPEED BOOST & JUMP POWER
-- ============================================================================
local speedActive = false
local jumpActive = false

speedBtn.MouseButton1Click:Connect(function()
	speedActive = not speedActive
	local char = joueurLocal.Character
	local humanoid = char and char:FindFirstChildOfClass("Humanoid")
	if humanoid then
		if speedActive then
			speedBtn.BackgroundColor3 = Color3.fromRGB(46, 204, 113)
			speedBtn.Text = "SPEED BOOST : ACTIF (50)"
			humanoid.WalkSpeed = 50
		else
			speedBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
			speedBtn.Text = "SPEED BOOST : INACTIF"
			humanoid.WalkSpeed = 16
		end
	end
end)

jumpBtn.MouseButton1Click:Connect(function()
	jumpActive = not jumpActive
	local char = joueurLocal.Character
	local humanoid = char and char:FindFirstChildOfClass("Humanoid")
	if humanoid then
		humanoid.UseJumpPower = true
		if jumpActive then
			jumpBtn.BackgroundColor3 = Color3.fromRGB(46, 204, 113)
			jumpBtn.Text = "JUMP POWER : ACTIF (120)"
			humanoid.JumpPower = 120
		else
			jumpBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
			jumpBtn.Text = "JUMP POWER : INACTIF"
			humanoid.JumpPower = 50
		end
	end
end)

-- ============================================================================
-- 5. CONTROLES SHIFT DROIT & DÉPLACEMENT DU PERSO
-- ============================================================================
local tailleOriginale = UDim2.new(0, 300, 0, 360)
local infoIn = TweenInfo.new(0.25, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
local infoOut = TweenInfo.new(0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
local enAnim = false

local function BasculerMenu()
	if enAnim then return end
	enAnim = true
	if not mainFrame.Visible then
		mainFrame.Size = UDim2.new(0, 0, 0, 0)
		mainFrame.Visible = true
		local anim = TweenService:Create(mainFrame, infoIn, {Size = tailleOriginale})
		anim:Play()
		anim.Completed:Wait()
	else
		local anim = TweenService:Create(mainFrame, infoOut, {Size = UDim2.new(0, 0, 0, 0)})
		anim:Play()
		anim.Completed:Wait()
		mainFrame.Visible = false
	end
	enAnim = false
end

closeButton.MouseButton1Click:Connect(BasculerMenu)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.LeftAlt then
		BasculerMenu()
	end
end)

-- Réinitialisation à la réapparition
joueurLocal.CharacterAdded:Connect(function()
	flyActive = false
	noclipActive = false
	speedActive = false
	jumpActive = false

	flyBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
	flyBtn.Text = "FLY : INACTIF"
	noclipBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
	noclipBtn.Text = "NOCLIP : INACTIF"
	speedBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
	speedBtn.Text = "SPEED BOOST : INACTIF"
	jumpBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
	jumpBtn.Text = "JUMP POWER : INACTIF"

	ArreterVol()
	if connexionNoclip then connexionNoclip:Disconnect() end
end)
