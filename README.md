-- ============================================================================
-- ⚡ CYBER CHEAT MENU V6 - OVERDRIVE EDITION (PC & MOBILE)
-- ============================================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")

local joueurLocal = Players.LocalPlayer
local mouse = joueurLocal:GetMouse()
local camera = workspace.CurrentCamera

-- ============================================================================
-- 1. CRÉATION DE L'INTERFACE & EFFETS VISUELS
-- ============================================================================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CyberCheatMenu_V6"
screenGui.ResetOnSpawn = false
screenGui.Parent = joueurLocal:WaitForChild("PlayerGui")

local blur = Instance.new("BlurEffect")
blur.Size = 0
blur.Parent = Lighting

-- Cadre Principal
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
mainFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
mainFrame.Size = UDim2.new(0, 460, 0, 650)
mainFrame.BackgroundColor3 = Color3.fromRGB(10, 12, 18)
mainFrame.BorderSizePixel = 0
mainFrame.Visible = false
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

local cornerFrame = Instance.new("UICorner")
cornerFrame.CornerRadius = UDim.new(0, 16)
cornerFrame.Parent = mainFrame

-- Bordure Néon Animée
local strokeFrame = Instance.new("UIStroke")
strokeFrame.Color = Color3.fromRGB(0, 230, 255)
strokeFrame.Thickness = 2.5
strokeFrame.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
strokeFrame.Parent = mainFrame

-- Animation Arc-en-ciel sur la bordure du menu
task.spawn(function()
	local hue = 0
	while true do
		hue = (hue + 0.002) % 1
		strokeFrame.Color = Color3.fromHSV(hue, 0.8, 1)
		task.wait(0.03)
	end
end)

-- En-tête
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 70)
header.BackgroundColor3 = Color3.fromRGB(15, 18, 28)
header.BorderSizePixel = 0
header.Parent = mainFrame

local cornerHeader = Instance.new("UICorner")
cornerHeader.CornerRadius = UDim.new(0, 16)
cornerHeader.Parent = header

-- Photo de Profil Headshot
local avatarImage = Instance.new("ImageLabel")
avatarImage.Size = UDim2.new(0, 48, 0, 48)
avatarImage.Position = UDim2.new(0, 14, 0, 11)
avatarImage.BackgroundTransparency = 1
avatarImage.Image = "rbxthumb://type=AvatarHeadShot&id=" .. joueurLocal.UserId .. "&w=150&h=150"
avatarImage.Parent = header

local cornerAvatar = Instance.new("UICorner")
cornerAvatar.CornerRadius = UDim.new(1, 0)
cornerAvatar.Parent = avatarImage

local avatarStroke = Instance.new("UIStroke")
avatarStroke.Color = Color3.fromRGB(0, 230, 255)
avatarStroke.Thickness = 2
avatarStroke.Parent = avatarImage

-- Titre & Status
local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(0, 280, 0, 24)
titleLabel.Position = UDim2.new(0, 72, 0, 12)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "⚡ OVERDRIVE MENU"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextSize = 17
titleLabel.Font = Enum.Font.FredokaOne
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = header

local subTitle = Instance.new("TextLabel")
subTitle.Size = UDim2.new(0, 280, 0, 18)
subTitle.Position = UDim2.new(0, 72, 0, 36)
subTitle.BackgroundTransparency = 1
subTitle.Text = "User: " .. joueurLocal.Name .. " | Status: Premium"
subTitle.TextColor3 = Color3.fromRGB(0, 230, 255)
subTitle.TextSize = 12
subTitle.Font = Enum.Font.SourceSansBold
subTitle.TextXAlignment = Enum.TextXAlignment.Left
subTitle.Parent = header

-- Bouton Fermer [X]
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 32, 0, 32)
closeBtn.Position = UDim2.new(1, -44, 0, 18)
closeBtn.BackgroundColor3 = Color3.fromRGB(235, 60, 80)
closeBtn.Text = "✕"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.TextSize = 16
closeBtn.Font = Enum.Font.FredokaOne
closeBtn.Parent = header

local cornerClose = Instance.new("UICorner")
cornerClose.CornerRadius = UDim.new(0, 8)
cornerClose.Parent = closeBtn

-- Liste des cheats (ScrollingFrame)
local scroll = Instance.new("ScrollingFrame")
scroll.Size = UDim2.new(1, -20, 1, -85)
scroll.Position = UDim2.new(0, 10, 0, 78)
scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0
scroll.ScrollBarThickness = 4
scroll.ScrollBarImageColor3 = Color3.fromRGB(0, 230, 255)
scroll.Parent = mainFrame

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 8)
listLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
listLayout.Parent = scroll

listLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
	scroll.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y + 15)
end)

-- ============================================================================
-- 2. BOUTON MOBILE MODERNE & TACTILE
-- ============================================================================
local mobileBtn = Instance.new("TextButton")
mobileBtn.Name = "MobileMenuButton"
mobileBtn.Size = UDim2.new(0, 60, 0, 60)
mobileBtn.Position = UDim2.new(0.88, -20, 0.75, 0)
mobileBtn.BackgroundColor3 = Color3.fromRGB(15, 18, 28)
mobileBtn.Text = "⚡\nMENU"
mobileBtn.TextColor3 = Color3.fromRGB(0, 230, 255)
mobileBtn.TextSize = 11
mobileBtn.Font = Enum.Font.FredokaOne
mobileBtn.Active = true
mobileBtn.Draggable = true
mobileBtn.Parent = screenGui

local cornerMobile = Instance.new("UICorner")
cornerMobile.CornerRadius = UDim.new(1, 0)
cornerMobile.Parent = mobileBtn

local strokeMobile = Instance.new("UIStroke")
strokeMobile.Color = Color3.fromRGB(0, 230, 255)
strokeMobile.Thickness = 2
strokeMobile.Parent = mobileBtn

-- Animation au clic mobile
mobileBtn.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		TweenService:Create(mobileBtn, TweenInfo.new(0.1), {Size = UDim2.new(0, 52, 0, 52)}):Play()
	end
end)
mobileBtn.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		TweenService:Create(mobileBtn, TweenInfo.new(0.1), {Size = UDim2.new(0, 60, 0, 60)}):Play()
	end
end)

-- Cercle Aimbot FOV
local aimbotFovCircle = Instance.new("Frame")
aimbotFovCircle.Size = UDim2.new(0, 200, 0, 200)
aimbotFovCircle.AnchorPoint = Vector2.new(0.5, 0.5)
aimbotFovCircle.Position = UDim2.new(0.5, 0, 0.5, 0)
aimbotFovCircle.BackgroundTransparency = 1
aimbotFovCircle.Visible = false
aimbotFovCircle.Parent = screenGui

local fovStroke = Instance.new("UIStroke")
fovStroke.Color = Color3.fromRGB(255, 50, 50)
fovStroke.Thickness = 1.5
fovStroke.Parent = aimbotFovCircle

local fovCorner = Instance.new("UICorner")
fovCorner.CornerRadius = UDim.new(1, 0)
fovCorner.Parent = aimbotFovCircle

-- ============================================================================
-- 3. FACTORY DE BOUTONS AVEC ANIMATIONS HOVER/PRESS
-- ============================================================================
local function CreerBouton(nom, icone)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 420, 0, 44)
	btn.BackgroundColor3 = Color3.fromRGB(20, 24, 36)
	btn.AutoButtonColor = false
	btn.Text = ""
	btn.Parent = scroll

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 10)
	corner.Parent = btn

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(40, 48, 68)
	stroke.Thickness = 1
	stroke.Parent = btn

	local labelTitle = Instance.new("TextLabel")
	labelTitle.Size = UDim2.new(0, 250, 1, 0)
	labelTitle.Position = UDim2.new(0, 15, 0, 0)
	labelTitle.BackgroundTransparency = 1
	labelTitle.Text = icone .. "  " .. nom
	labelTitle.TextColor3 = Color3.fromRGB(210, 215, 230)
	labelTitle.TextSize = 14
	labelTitle.Font = Enum.Font.FredokaOne
	labelTitle.TextXAlignment = Enum.TextXAlignment.Left
	labelTitle.Parent = btn

	local statusBadge = Instance.new("TextLabel")
	statusBadge.Size = UDim2.new(0, 75, 0, 24)
	statusBadge.Position = UDim2.new(1, -85, 0.5, -12)
	statusBadge.BackgroundColor3 = Color3.fromRGB(30, 36, 50)
	statusBadge.Text = "OFF"
	statusBadge.TextColor3 = Color3.fromRGB(140, 145, 160)
	statusBadge.TextSize = 11
	statusBadge.Font = Enum.Font.SourceSansBold
	statusBadge.Parent = btn

	local cornerBadge = Instance.new("UICorner")
	cornerBadge.CornerRadius = UDim.new(0, 6)
	cornerBadge.Parent = statusBadge

	-- Effet Hover
	btn.MouseEnter:Connect(function()
		TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(28, 34, 50)}):Play()
	end)
	btn.MouseLeave:Connect(function()
		TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(20, 24, 36)}):Play()
	end)

	return btn, stroke, statusBadge
end

local function ChangerEtat(btn, stroke, badge, actif)
	if actif then
		TweenService:Create(badge, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(0, 200, 120), TextColor3 = Color3.fromRGB(255, 255, 255)}):Play()
		badge.Text = "ON"
		stroke.Color = Color3.fromRGB(0, 230, 150)
	else
		TweenService:Create(badge, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(30, 36, 50), TextColor3 = Color3.fromRGB(140, 145, 160)}):Play()
		badge.Text = "OFF"
		stroke.Color = Color3.fromRGB(40, 48, 68)
	end
end

-- Instanciation des boutons
local flyBtn, flyStroke, flyBadge           = CreerBouton("Fly Mode V2", "🚀")
local noclipBtn, noclipStroke, noclipBadge   = CreerBouton("Noclip (Traverse Murs)", "👻")
local speedBtn, speedStroke, speedBadge     = CreerBouton("Vitesse x3 (Speed)", "⚡")
local jumpBtn, jumpStroke, jumpBadge       = CreerBouton("Saut Amélioré", "🦘")
local infJumpBtn, infJumpStroke, infBadge   = CreerBouton("Sauts Infinis", "🥷")
local aimbotBtn, aimbotStroke, aimBadge     = CreerBouton("Lock Aimbot", "🔒")
local espBtn, espStroke, espBadge           = CreerBouton("Wallhack ESP + Distance", "👁️")
local hitboxBtn, hitboxStroke, hitBadge     = CreerBouton("Hitbox Expander", "🎯")
local spinBtn, spinStroke, spinBadge       = CreerBouton("Spinbot", "🌀")
local gravBtn, gravStroke, gravBadge       = CreerBouton("Gravité Lunaire", "🌕")
local invisBtn, invisStroke, invisBadge     = CreerBouton("Mode Fantôme", "👤")
local fovBtn, fovStroke, fovBadge           = CreerBouton("Super Vision FOV", "🎥")
local fbBtn, fbStroke, fbBadge             = CreerBouton("Fullbright (Lumière)", "💡")
local tpBtn, tpStroke, tpBadge             = CreerBouton("Outil TP (Click Click)", "📍")

-- ============================================================================
-- 4. SCRIPTS DES FONCTIONNALITÉS
-- ============================================================================

-- FLY
local flyActive, connFly, bGyro, bVel = false, nil, nil, nil
flyBtn.MouseButton1Click:Connect(function()
	flyActive = not flyActive
	ChangerEtat(flyBtn, flyStroke, flyBadge, flyActive)
	if flyActive then
		local char = joueurLocal.Character
		if not char then return end
		local root = char:FindFirstChild("HumanoidRootPart")
		bGyro = Instance.new("BodyGyro", root)
		bGyro.P, bGyro.maxTorque = 9e4, Vector3.new(9e5, 9e5, 9e5)
		bVel = Instance.new("BodyVelocity", root)
		bVel.maxForce = Vector3.new(9e5, 9e5, 9e5)
		
		connFly = RunService.RenderStepped:Connect(function()
			if flyActive and joueurLocal.Character and joueurLocal.Character:FindFirstChild("HumanoidRootPart") then
				local dir = Vector3.zero
				if UserInputService:IsKeyDown(Enum.KeyCode.W) or UserInputService:IsKeyDown(Enum.KeyCode.Z) then dir += camera.CFrame.LookVector end
				if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir -= camera.CFrame.LookVector end
				if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir += camera.CFrame.RightVector end
				if UserInputService:IsKeyDown(Enum.KeyCode.Q) or UserInputService:IsKeyDown(Enum.KeyCode.A) then dir -= camera.CFrame.RightVector end
				if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir += Vector3.new(0, 1, 0) end
				if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then dir -= Vector3.new(0, 1, 0) end
				
				bGyro.cframe = camera.CFrame
				bVel.velocity = (dir.Magnitude > 0) and (dir.Unit * 70) or Vector3.zero
			end
		end)
	else
		if connFly then connFly:Disconnect() end
		if bGyro then bGyro:Destroy() end
		if bVel then bVel:Destroy() end
	end
end)

-- NOCLIP
local noclipActive, connNoclip = false, nil
noclipBtn.MouseButton1Click:Connect(function()
	noclipActive = not noclipActive
	ChangerEtat(noclipBtn, noclipStroke, noclipBadge, noclipActive)
	if noclipActive then
		connNoclip = RunService.Stepped:Connect(function()
			if joueurLocal.Character then
				for _, part in pairs(joueurLocal.Character:GetDescendants()) do
					if part:IsA("BasePart") then part.CanCollide = false end
				end
			end
		end)
	elseif connNoclip then connNoclip:Disconnect() end
end)

-- SPEED & JUMP
local speedActive = false
speedBtn.MouseButton1Click:Connect(function()
	speedActive = not speedActive
	ChangerEtat(speedBtn, speedStroke, speedBadge, speedActive)
	local hum = joueurLocal.Character and joueurLocal.Character:FindFirstChildOfClass("Humanoid")
	if hum then hum.WalkSpeed = speedActive and 60 or 16 end
end)

local jumpActive = false
jumpBtn.MouseButton1Click:Connect(function()
	jumpActive = not jumpActive
	ChangerEtat(jumpBtn, jumpStroke, jumpBadge, jumpActive)
	local hum = joueurLocal.Character and joueurLocal.Character:FindFirstChildOfClass("Humanoid")
	if hum then hum.UseJumpPower = true hum.JumpPower = jumpActive and 120 or 50 end
end)

-- INFINITE JUMP
local infJumpActive = false
infJumpBtn.MouseButton1Click:Connect(function()
	infJumpActive = not infJumpActive
	ChangerEtat(infJumpBtn, infJumpStroke, infBadge, infJumpActive)
end)

UserInputService.JumpRequest:Connect(function()
	if infJumpActive and joueurLocal.Character then
		local hum = joueurLocal.Character:FindFirstChildOfClass("Humanoid")
		if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
	end
end)

-- AIMBOT PRO
local aimbotActive, connAimbot = false, nil
aimbotBtn.MouseButton1Click:Connect(function()
	aimbotActive = not aimbotActive
	ChangerEtat(aimbotBtn, aimbotStroke, aimBadge, aimbotActive)
	aimbotFovCircle.Visible = aimbotActive

	if aimbotActive then
		connAimbot = RunService.RenderStepped:Connect(function()
			local distCible, cible = 100, nil
			local screenCenter = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)

			for _, p in pairs(Players:GetPlayers()) do
				if p ~= joueurLocal and p.Character and p.Character:FindFirstChild("Head") then
					local headPos, visible = camera:WorldToViewportPoint(p.Character.Head.Position)
					if visible then
						local dist = (Vector2.new(headPos.X, headPos.Y) - screenCenter).Magnitude
						if dist < distCible then
							distCible = dist
							cible = p.Character.Head
						end
					end
				end
			end

			if cible then
				camera.CFrame = CFrame.new(camera.CFrame.Position, cible.Position)
			end
		end)
	elseif connAimbot then connAimbot:Disconnect() end
end)

-- ESP / WALLHACK
local espActive = false
espBtn.MouseButton1Click:Connect(function()
	espActive = not espActive
	ChangerEtat(espBtn, espStroke, espBadge, espActive)
	
	for _, p in pairs(Players:GetPlayers()) do
		if p ~= joueurLocal and p.Character then
			if espActive then
				if not p.Character:FindFirstChild("ESP_Glow") then
					local h = Instance.new("Highlight", p.Character)
					h.Name = "ESP_Glow"
					h.FillColor = Color3.fromRGB(255, 30, 80)
					h.OutlineColor = Color3.fromRGB(255, 255, 255)
				end
			else
				if p.Character:FindFirstChild("ESP_Glow") then p.Character.ESP_Glow:Destroy() end
			end
		end
	end
end)

-- HITBOX EXPANDER
local hitboxActive, connHitbox = false, nil
hitboxBtn.MouseButton1Click:Connect(function()
	hitboxActive = not hitboxActive
	ChangerEtat(hitboxBtn, hitboxStroke, hitBadge, hitboxActive)
	if hitboxActive then
		connHitbox = RunService.RenderStepped:Connect(function()
			for _, p in pairs(Players:GetPlayers()) do
				if p ~= joueurLocal and p.Character and p.Character:FindFirstChild("Head") then
					p.Character.Head.Size = Vector3.new(4.5, 4.5, 4.5)
					p.Character.Head.Transparency = 0.5
				end
			end
		end)
	else
		if connHitbox then connHitbox:Disconnect() end
		for _, p in pairs(Players:GetPlayers()) do
			if p ~= joueurLocal and p.Character and p.Character:FindFirstChild("Head") then
				p.Character.Head.Size = Vector3.new(1.2, 1.2, 1.2)
				p.Character.Head.Transparency = 0
			end
		end
	end
end)

-- SPINBOT & GRAVITÉ & INVISIBILITÉ & FOV & LIGHTING
local spinActive, connSpin = false, nil
spinBtn.MouseButton1Click:Connect(function()
	spinActive = not spinActive
	ChangerEtat(spinBtn, spinStroke, spinBadge, spinActive)
	if spinActive then
		connSpin = RunService.RenderStepped:Connect(function()
			if joueurLocal.Character and joueurLocal.Character:FindFirstChild("HumanoidRootPart") then
				joueurLocal.Character.HumanoidRootPart.CFrame *= CFrame.Angles(0, math.rad(40), 0)
			end
		end)
	elseif connSpin then connSpin:Disconnect() end
end)

local gravActive = false
gravBtn.MouseButton1Click:Connect(function()
	gravActive = not gravActive
	ChangerEtat(gravBtn, gravStroke, gravBadge, gravActive)
	workspace.Gravity = gravActive and 35 or 196.2
end)

local invisActive = false
invisBtn.MouseButton1Click:Connect(function()
	invisActive = not invisActive
	ChangerEtat(invisBtn, invisStroke, invisBadge, invisActive)
	if joueurLocal.Character then
		for _, part in pairs(joueurLocal.Character:GetChildren()) do
			if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then part.Transparency = invisActive and 0.85 or 0 end
		end
	end
end)

local fovActive = false
fovBtn.MouseButton1Click:Connect(function()
	fovActive = not fovActive
	ChangerEtat(fovBtn, fovStroke, fovBadge, fovActive)
	camera.FieldOfView = fovActive and 110 or 70
end)

local fbActive = false
fbBtn.MouseButton1Click:Connect(function()
	fbActive = not fbActive
	ChangerEtat(fbBtn, fbStroke, fbBadge, fbActive)
	Lighting.Brightness = fbActive and 3 or 2
	Lighting.ClockTime = fbActive and 14 or 12
	Lighting.GlobalShadows = not fbActive
end)

-- TP TOOL
tpBtn.MouseButton1Click:Connect(function()
	local bp = joueurLocal:FindFirstChildOfClass("Backpack")
	if bp and not bp:FindFirstChild("TP Tool") then
		local tool = Instance.new("Tool", bp)
		tool.Name = "TP Tool"
		tool.RequiresHandle = false
		tool.Activated:Connect(function()
			if joueurLocal.Character and joueurLocal.Character:FindFirstChild("HumanoidRootPart") then
				joueurLocal.Character.HumanoidRootPart.CFrame = CFrame.new(mouse.Hit.Position + Vector3.new(0, 3, 0))
			end
		end)
	end
	ChangerEtat(tpBtn, tpStroke, tpBadge, true)
	task.wait(1)
	ChangerEtat(tpBtn, tpStroke, tpBadge, false)
end)

-- ============================================================================
-- 5. OUVERTURE / FERMETURE AVEC TWEEN
-- ============================================================================
local tailleComplete = UDim2.new(0, 460, 0, 650)
local tIn = TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
local tOut = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
local enAnimation = false

local function BasculerAffichage()
	if enAnimation then return end
	enAnimation = true

	if not mainFrame.Visible then
		mainFrame.Size = UDim2.new(0, 0, 0, 0)
		mainFrame.Visible = true
		TweenService:Create(blur, tIn, {Size = 18}):Play()
		local a = TweenService:Create(mainFrame, tIn, {Size = tailleComplete})
		a:Play()
		a.Completed:Wait()
	else
		TweenService:Create(blur, tOut, {Size = 0}):Play()
		local a = TweenService:Create(mainFrame, tOut, {Size = UDim2.new(0, 0, 0, 0)})
		a:Play()
		a.Completed:Wait()
		mainFrame.Visible = false
	end
	enAnimation = false
end

closeBtn.MouseButton1Click:Connect(BasculerAffichage)
mobileBtn.MouseButton1Click:Connect(BasculerAffichage)

UserInputService.InputBegan:Connect(function(input, gpe)
	if gpe then return end
	if input.KeyCode == Enum.KeyCode.LeftAlt then
		BasculerAffichage()
	end
end)
