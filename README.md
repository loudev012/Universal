-- ============================================================================
-- ⚡ CYBER CHEAT MENU V10 - OMNI GOD MODE (NEXT-GEN GLASSMORPHISM)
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
-- 1. BASE DE L'INTERFACE GRAPHIQUE (GLASSMORPHISM)
-- ============================================================================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CyberCheatMenu_V10_Omni"
screenGui.ResetOnSpawn = false
screenGui.Parent = joueurLocal:WaitForChild("PlayerGui")

local blur = Instance.new("BlurEffect")
blur.Size = 0
blur.Parent = Lighting

-- Système de Notifications Toasts
local notifContainer = Instance.new("Frame")
notifContainer.Size = UDim2.new(0, 280, 0, 220)
notifContainer.Position = UDim2.new(1, -290, 1, -230)
notifContainer.BackgroundTransparency = 1
notifContainer.Parent = screenGui

local notifLayout = Instance.new("UIListLayout")
notifLayout.VerticalAlignment = Enum.VerticalAlignment.Bottom
notifLayout.Padding = UDim.new(0, 6)
notifLayout.Parent = notifContainer

local function EnvoyerNotification(texte, couleur)
	local notif = Instance.new("Frame")
	notif.Size = UDim2.new(1, 0, 0, 38)
	notif.BackgroundColor3 = Color3.fromRGB(10, 14, 22)
	notif.BackgroundTransparency = 0.15
	notif.Parent = notifContainer

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 8)
	corner.Parent = notif

	local stroke = Instance.new("UIStroke")
	stroke.Color = couleur or Color3.fromRGB(0, 230, 255)
	stroke.Thickness = 1.5
	stroke.Parent = notif

	local txt = Instance.new("TextLabel")
	txt.Size = UDim2.new(1, -10, 1, 0)
	txt.Position = UDim2.new(0, 10, 0, 0)
	txt.BackgroundTransparency = 1
	txt.Text = "⚡ " .. texte
	txt.TextColor3 = couleur or Color3.fromRGB(0, 230, 255)
	txt.TextSize = 13
	txt.Font = Enum.Font.FredokaOne
	txt.TextXAlignment = Enum.TextXAlignment.Left
	txt.Parent = notif

	task.delay(2.8, function()
		TweenService:Create(notif, TweenInfo.new(0.4), {BackgroundTransparency = 1}):Play()
		TweenService:Create(txt, TweenInfo.new(0.4), {TextTransparency = 1}):Play()
		TweenService:Create(stroke, TweenInfo.new(0.4), {Transparency = 1}):Play()
		task.wait(0.4)
		notif:Destroy()
	end)
end

-- Cadre Principal Glassmorphism
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
mainFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
mainFrame.Size = UDim2.new(0, 520, 0, 680)
mainFrame.BackgroundColor3 = Color3.fromRGB(12, 16, 26)
mainFrame.BackgroundTransparency = 0.1
mainFrame.BorderSizePixel = 0
mainFrame.Visible = false
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

local cornerFrame = Instance.new("UICorner")
cornerFrame.CornerRadius = UDim.new(0, 18)
cornerFrame.Parent = mainFrame

local strokeFrame = Instance.new("UIStroke")
strokeFrame.Color = Color3.fromRGB(0, 230, 255)
strokeFrame.Thickness = 2
strokeFrame.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
strokeFrame.Parent = mainFrame

-- Bordure RGB
task.spawn(function()
	local hue = 0
	while true do
		hue = (hue + 0.002) % 1
		strokeFrame.Color = Color3.fromHSV(hue, 0.85, 1)
		task.wait(0.03)
	end
end)

-- En-tête
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 75)
header.BackgroundColor3 = Color3.fromRGB(18, 24, 38)
header.BorderSizePixel = 0
header.Parent = mainFrame

local cornerHeader = Instance.new("UICorner")
cornerHeader.CornerRadius = UDim.new(0, 18)
cornerHeader.Parent = header

local avatarImage = Instance.new("ImageLabel")
avatarImage.Size = UDim2.new(0, 52, 0, 52)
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

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(0, 280, 0, 24)
titleLabel.Position = UDim2.new(0, 78, 0, 14)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "🌀 OMNI GOD MODE V10"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextSize = 18
titleLabel.Font = Enum.Font.FredokaOne
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = header

local subTitle = Instance.new("TextLabel")
subTitle.Size = UDim2.new(0, 280, 0, 18)
subTitle.Position = UDim2.new(0, 78, 0, 38)
subTitle.BackgroundTransparency = 1
subTitle.Text = "Player: " .. joueurLocal.Name .. " | Status: UNSTOPPABLE"
subTitle.TextColor3 = Color3.fromRGB(0, 230, 255)
subTitle.TextSize = 12
subTitle.Font = Enum.Font.SourceSansBold
subTitle.TextXAlignment = Enum.TextXAlignment.Left
subTitle.Parent = header

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 34, 0, 34)
closeBtn.Position = UDim2.new(1, -48, 0, 20)
closeBtn.BackgroundColor3 = Color3.fromRGB(240, 50, 75)
closeBtn.Text = "✕"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.TextSize = 16
closeBtn.Font = Enum.Font.FredokaOne
closeBtn.Parent = header

local cornerClose = Instance.new("UICorner")
cornerClose.CornerRadius = UDim.new(0, 8)
cornerClose.Parent = closeBtn

-- Barre de recherche dynamique
local searchBox = Instance.new("TextBox")
searchBox.Size = UDim2.new(1, -30, 0, 36)
searchBox.Position = UDim2.new(0, 15, 0, 85)
searchBox.BackgroundColor3 = Color3.fromRGB(20, 26, 42)
searchBox.PlaceholderText = "🔍 Rechercher un cheat (ex: fly, esp, invis)..."
searchBox.PlaceholderColor3 = Color3.fromRGB(120, 130, 150)
searchBox.Text = ""
searchBox.TextColor3 = Color3.fromRGB(255, 255, 255)
searchBox.TextSize = 13
searchBox.Font = Enum.Font.FredokaOne
searchBox.Parent = mainFrame

local searchCorner = Instance.new("UICorner")
searchCorner.CornerRadius = UDim.new(0, 8)
searchCorner.Parent = searchBox

local searchStroke = Instance.new("UIStroke")
searchStroke.Color = Color3.fromRGB(40, 50, 75)
searchStroke.Thickness = 1
searchStroke.Parent = searchBox

-- Zone de scroll des modules
local scroll = Instance.new("ScrollingFrame")
scroll.Size = UDim2.new(1, -20, 1, -135)
scroll.Position = UDim2.new(0, 10, 0, 130)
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
	scroll.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y + 20)
end)

-- Filtrage dynamique
searchBox:GetPropertyChangedSignal("Text"):Connect(function()
	local query = string.lower(searchBox.Text)
	for _, child in pairs(scroll:GetChildren()) do
		if child:IsA("TextButton") then
			if query == "" or string.find(string.lower(child.Name), query) then
				child.Visible = true
			else
				child.Visible = false
			end
		end
	end
end)

-- Bouton Mobile Flottant
local mobileBtn = Instance.new("TextButton")
mobileBtn.Name = "MobileMenuButton"
mobileBtn.Size = UDim2.new(0, 64, 0, 64)
mobileBtn.Position = UDim2.new(0.88, -20, 0.75, 0)
mobileBtn.BackgroundColor3 = Color3.fromRGB(15, 20, 32)
mobileBtn.Text = "🌀\nV10"
mobileBtn.TextColor3 = Color3.fromRGB(0, 230, 255)
mobileBtn.TextSize = 13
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

-- FOV Circle
local aimbotFovCircle = Instance.new("Frame")
aimbotFovCircle.Size = UDim2.new(0, 180, 0, 180)
aimbotFovCircle.AnchorPoint = Vector2.new(0.5, 0.5)
aimbotFovCircle.Position = UDim2.new(0.5, 0, 0.5, 0)
aimbotFovCircle.BackgroundTransparency = 1
aimbotFovCircle.Visible = false
aimbotFovCircle.Parent = screenGui

local fovStroke = Instance.new("UIStroke")
fovStroke.Color = Color3.fromRGB(255, 50, 80)
fovStroke.Thickness = 1.5
fovStroke.Parent = aimbotFovCircle

local fovCorner = Instance.new("UICorner")
fovCorner.CornerRadius = UDim.new(1, 0)
fovCorner.Parent = aimbotFovCircle

-- ============================================================================
-- 2. GÉNÉRATEUR DE BOUTONS V10
-- ============================================================================
local function CreerBouton(nom, icone)
	local btn = Instance.new("TextButton")
	btn.Name = nom
	btn.Size = UDim2.new(0, 480, 0, 46)
	btn.BackgroundColor3 = Color3.fromRGB(20, 26, 40)
	btn.AutoButtonColor = false
	btn.Text = ""
	btn.Parent = scroll

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 10)
	corner.Parent = btn

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(40, 52, 78)
	stroke.Thickness = 1
	stroke.Parent = btn

	local labelTitle = Instance.new("TextLabel")
	labelTitle.Size = UDim2.new(0, 300, 1, 0)
	labelTitle.Position = UDim2.new(0, 16, 0, 0)
	labelTitle.BackgroundTransparency = 1
	labelTitle.Text = icone .. "  " .. nom
	labelTitle.TextColor3 = Color3.fromRGB(220, 228, 245)
	labelTitle.TextSize = 14
	labelTitle.Font = Enum.Font.FredokaOne
	labelTitle.TextXAlignment = Enum.TextXAlignment.Left
	labelTitle.Parent = btn

	local statusBadge = Instance.new("TextLabel")
	statusBadge.Size = UDim2.new(0, 75, 0, 26)
	statusBadge.Position = UDim2.new(1, -88, 0.5, -13)
	statusBadge.BackgroundColor3 = Color3.fromRGB(30, 38, 56)
	statusBadge.Text = "OFF"
	statusBadge.TextColor3 = Color3.fromRGB(140, 148, 165)
	statusBadge.TextSize = 11
	statusBadge.Font = Enum.Font.SourceSansBold
	statusBadge.Parent = btn

	local cornerBadge = Instance.new("UICorner")
	cornerBadge.CornerRadius = UDim.new(0, 6)
	cornerBadge.Parent = statusBadge

	btn.MouseEnter:Connect(function()
		TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(28, 36, 56)}):Play()
	end)
	btn.MouseLeave:Connect(function()
		TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(20, 26, 40)}):Play()
	end)

	return btn, stroke, statusBadge
end

local function ChangerEtat(btn, stroke, badge, actif, nomModule)
	if actif then
		TweenService:Create(badge, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(0, 210, 130), TextColor3 = Color3.fromRGB(255, 255, 255)}):Play()
		badge.Text = "ON"
		stroke.Color = Color3.fromRGB(0, 230, 150)
		EnvoyerNotification(nomModule .. " Activé !", Color3.fromRGB(0, 230, 150))
	else
		TweenService:Create(badge, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(30, 38, 56), TextColor3 = Color3.fromRGB(140, 148, 165)}):Play()
		badge.Text = "OFF"
		stroke.Color = Color3.fromRGB(40, 52, 78)
		EnvoyerNotification(nomModule .. " Désactivé", Color3.fromRGB(255, 80, 80))
	end
end

-- Création des 18 boutons de fonctionnalités
local invisBtn, invisStroke, invisBadge     = CreerBouton("Invisibilité Spectre V10", "👻")
local flyBtn, flyStroke, flyBadge           = CreerBouton("Vol Ultra-Smooth V3", "🚀")
local noclipBtn, noclipStroke, noclipBadge   = CreerBouton("Noclip Bypass", "🧱")
local godBtn, godStroke, godBadge           = CreerBouton("Godmode / Anti-Ragdoll", "🛡️")
local afkBtn, afkStroke, afkBadge           = CreerBouton("Anti-AFK Protection", "🤖")
local triggerBtn, trigStroke, trigBadge     = CreerBouton("TriggerBot Auto-Shoot", "🔫")
local speedBtn, speedStroke, speedBadge     = CreerBouton("Speed Boost (90)", "⚡")
local jumpBtn, jumpStroke, jumpBadge       = CreerBouton("Super Saut (150)", "🦘")
local infJumpBtn, infJumpStroke, infBadge   = CreerBouton("Sauts Infinis", "🥷")
local aimbotBtn, aimbotStroke, aimBadge     = CreerBouton("Aimbot Smooth Auto-Lock", "🔒")
local espBtn, espStroke, espBadge           = CreerBouton("ESP Wallhack & Tracers", "👁️")
local magnetBtn, magnetStroke, magnetBadge = CreerBouton("Magnet / Bring All Items", "🧲")
local btoolsBtn, btoolsStroke, btoolsBadge = CreerBouton("Btools (Building Tools)", "🛠️")
local hitboxBtn, hitboxStroke, hitBadge     = CreerBouton("Hitbox Expander XXL", "🎯")
local spinBtn, spinStroke, spinBadge       = CreerBouton("Spinbot Turbo 360", "🌀")
local gravBtn, gravStroke, gravBadge       = CreerBouton("Gravité Zero-G", "🌕")
local fovBtn, fovStroke, fovBadge           = CreerBouton("FOV Ultra Wide (120)", "🎥")
local fbBtn, fbStroke, fbBadge             = CreerBouton("Fullbright Vision", "💡")
local tpBtn, tpStroke, tpBadge             = CreerBouton("Teleport Tool Click", "📍")

-- ============================================================================
-- 3. LOGIQUE COMPLÈTE ET CORRIGÉE DES MODULES
-- ============================================================================

-- 1. INVISIBILITÉ SPECTRE V10
local invisActive = false
local function AppliquerInvisibiliteTotale(perso)
	if not perso then return end
	for _, obj in pairs(perso:GetDescendants()) do
		if obj:IsA("BasePart") and obj.Name ~= "HumanoidRootPart" then
			obj.Transparency = invisActive and 1 or 0
		elseif obj:IsA("Decal") or obj:IsA("Texture") then
			obj.Transparency = invisActive and 1 or 0
		elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") or obj:IsA("Sparkles") or obj:IsA("Fire") then
			obj.Enabled = not invisActive
		elseif obj:IsA("Light") then
			obj.Enabled = not invisActive
		end
	end
end

invisBtn.MouseButton1Click:Connect(function()
	invisActive = not invisActive
	ChangerEtat(invisBtn, invisStroke, invisBadge, invisActive, "Invisibilité Spectre")
	AppliquerInvisibiliteTotale(joueurLocal.Character)
end)

joueurLocal.CharacterAdded:Connect(function(nouveauPerso)
	nouveauPerso:WaitForChild("Humanoid")
	task.wait(0.5)
	if invisActive then AppliquerInvisibiliteTotale(nouveauPerso) end
end)

-- 2. VOL ULTRA-SMOOTH V3
local flyActive, connFly, bGyro, bVel = false, nil, nil, nil
flyBtn.MouseButton1Click:Connect(function()
	flyActive = not flyActive
	ChangerEtat(flyBtn, flyStroke, flyBadge, flyActive, "Vol Ultra-Smooth")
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
				bVel.velocity = (dir.Magnitude > 0) and (dir.Unit * 90) or Vector3.zero
			end
		end)
	else
		if connFly then connFly:Disconnect() end
		if bGyro then bGyro:Destroy() end
		if bVel then bVel:Destroy() end
	end
end)

-- 3. NOCLIP
local noclipActive, connNoclip = false, nil
noclipBtn.MouseButton1Click:Connect(function()
	noclipActive = not noclipActive
	ChangerEtat(noclipBtn, noclipStroke, noclipBadge, noclipActive, "Noclip")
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

-- 4. GODMODE / ANTI-RAGDOLL
local godActive, connGod = false, nil
godBtn.MouseButton1Click:Connect(function()
	godActive = not godActive
	ChangerEtat(godBtn, godStroke, godBadge, godActive, "Godmode")
	if godActive then
		connGod = RunService.RenderStepped:Connect(function()
			if joueurLocal.Character then
				local hum = joueurLocal.Character:FindFirstChildOfClass("Humanoid")
				if hum then
					hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
					hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
				end
			end
		end)
	elseif connGod then connGod:Disconnect() end
end)

-- 5. ANTI-AFK PROTECTION
local afkActive, connAfk = false, nil
afkBtn.MouseButton1Click:Connect(function()
	afkActive = not afkActive
	ChangerEtat(afkBtn, afkStroke, afkBadge, afkActive, "Anti-AFK")
	if afkActive then
		local vu = game:GetService("VirtualUser")
		connAfk = joueurLocal.Idled:Connect(function()
			vu:Button2Down(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
			task.wait(1)
			vu:Button2Up(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
		end)
	elseif connAfk then connAfk:Disconnect() end
end)

-- 6. TRIGGERBOT AUTO-SHOOT
local triggerActive, connTrigger = false, nil
triggerBtn.MouseButton1Click:Connect(function()
	triggerActive = not triggerActive
	ChangerEtat(triggerBtn, trigStroke, trigBadge, triggerActive, "TriggerBot")
	if triggerActive then
		connTrigger = RunService.RenderStepped:Connect(function()
			local target = mouse.Target
			if target and target.Parent and target.Parent:FindFirstChildOfClass("Humanoid") then
				local playerTarget = Players:GetPlayerFromCharacter(target.Parent)
				if playerTarget and playerTarget ~= joueurLocal then
					mouse1click()
				end
			end
		end)
	elseif connTrigger then connTrigger:Disconnect() end
end)

-- 7. SPEED & JUMP BOOST
local speedActive = false
speedBtn.MouseButton1Click:Connect(function()
	speedActive = not speedActive
	ChangerEtat(speedBtn, speedStroke, speedBadge, speedActive, "Speed Boost")
	local hum = joueurLocal.Character and joueurLocal.Character:FindFirstChildOfClass("Humanoid")
	if hum then hum.WalkSpeed = speedActive and 90 or 16 end
end)

local jumpActive = false
jumpBtn.MouseButton1Click:Connect(function()
	jumpActive = not jumpActive
	ChangerEtat(jumpBtn, jumpStroke, jumpBadge, jumpActive, "Super Saut")
	local hum = joueurLocal.Character and joueurLocal.Character:FindFirstChildOfClass("Humanoid")
	if hum then hum.UseJumpPower = true hum.JumpPower = jumpActive and 150 or 50 end
end)

-- 8. SAUTS INFINIS
local infJumpActive = false
infJumpBtn.MouseButton1Click:Connect(function()
	infJumpActive = not infJumpActive
	ChangerEtat(infJumpBtn, infJumpStroke, infBadge, infJumpActive, "Sauts Infinis")
end)
UserInputService.JumpRequest:Connect(function()
	if infJumpActive and joueurLocal.Character then
		local hum = joueurLocal.Character:FindFirstChildOfClass("Humanoid")
		if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
	end
end)

-- 9. AIMBOT SMOOTH
local aimbotActive, connAimbot = false, nil
aimbotBtn.MouseButton1Click:Connect(function()
	aimbotActive = not aimbotActive
	ChangerEtat(aimbotBtn, aimbotStroke, aimBadge, aimbotActive, "Aimbot Smooth")
	aimbotFovCircle.Visible = aimbotActive

	if aimbotActive then
		connAimbot = RunService.RenderStepped:Connect(function()
			local distCible, cible = 110, nil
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
				local targetCF = CFrame.new(camera.CFrame.Position, cible.Position)
				camera.CFrame = camera.CFrame:Lerp(targetCF, 0.3)
			end
		end)
	elseif connAimbot then connAimbot:Disconnect() end
end)

-- 10. ESP WALLHACK
local espActive = false
espBtn.MouseButton1Click:Connect(function()
	espActive = not espActive
	ChangerEtat(espBtn, espStroke, espBadge, espActive, "ESP Wallhack")
	for _, p in pairs(Players:GetPlayers()) do
		if p ~= joueurLocal and p.Character then
			if espActive then
				if not p.Character:FindFirstChild("ApexESP") then
					local h = Instance.new("Highlight", p.Character)
					h.Name = "ApexESP"
					h.FillColor = Color3.fromRGB(0, 230, 255)
					h.OutlineColor = Color3.fromRGB(255, 255, 255)
				end
			else
				if p.Character:FindFirstChild("ApexESP") then p.Character.ApexESP:Destroy() end
			end
		end
	end
end)

-- 11. MAGNET ITEMS
magnetBtn.MouseButton1Click:Connect(function()
	local count = 0
	if joueurLocal.Character and joueurLocal.Character:FindFirstChild("HumanoidRootPart") then
		local myPos = joueurLocal.Character.HumanoidRootPart.Position
		for _, item in pairs(workspace:GetDescendants()) do
			if item:IsA("Tool") and item:FindFirstChild("Handle") then
				item.Handle.CFrame = CFrame.new(myPos + Vector3.new(0, 1, 0))
				count += 1
			end
		end
	end
	EnvoyerNotification(count .. " Objets attirés !", Color3.fromRGB(0, 230, 150))
end)

-- 12. BTOOLS (BUILDING TOOLS)
btoolsBtn.MouseButton1Click:Connect(function()
	local bp = joueurLocal:FindFirstChildOfClass("Backpack")
	if bp then
		local t1 = Instance.new("HopperBin", bp) t1.BinType = Enum.BinType.Hammer
		local t2 = Instance.new("HopperBin", bp) t2.BinType = Enum.BinType.Clone
		local t3 = Instance.new("HopperBin", bp) t3.BinType = Enum.BinType.Grab
	end
	EnvoyerNotification("Btools ajoutés à votre inventaire !", Color3.fromRGB(0, 230, 150))
end)

-- 13. HITBOX EXPANDER XXL
local hitboxActive, connHitbox = false, nil
hitboxBtn.MouseButton1Click:Connect(function()
	hitboxActive = not hitboxActive
	ChangerEtat(hitboxBtn, hitboxStroke, hitBadge, hitboxActive, "Hitbox XXL")
	if hitboxActive then
		connHitbox = RunService.RenderStepped:Connect(function()
			for _, p in pairs(Players:GetPlayers()) do
				if p ~= joueurLocal and p.Character and p.Character:FindFirstChild("Head") then
					p.Character.Head.Size = Vector3.new(6.5, 6.5, 6.5)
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

-- 14. SPINBOT, GRAVITÉ, FOV, FULLBRIGHT & TELEPORT
local spinActive, connSpin = false, nil
spinBtn.MouseButton1Click:Connect(function()
	spinActive = not spinActive
	ChangerEtat(spinBtn, spinStroke, spinBadge, spinActive, "Spinbot Turbo")
	if spinActive then
		connSpin = RunService.RenderStepped:Connect(function()
			if joueurLocal.Character and joueurLocal.Character:FindFirstChild("HumanoidRootPart") then
				joueurLocal.Character.HumanoidRootPart.CFrame *= CFrame.Angles(0, math.rad(50), 0)
			end
		end)
	elseif connSpin then connSpin:Disconnect() end
end)

local gravActive = false
gravBtn.MouseButton1Click:Connect(function()
	gravActive = not gravActive
	ChangerEtat(gravBtn, gravStroke, gravBadge, gravActive, "Gravité Zero-G")
	workspace.Gravity = gravActive and 15 or 196.2
end)

local fovActive = false
fovBtn.MouseButton1Click:Connect(function()
	fovActive = not fovActive
	ChangerEtat(fovBtn, fovStroke, fovBadge, fovActive, "FOV Ultra Wide")
	camera.FieldOfView = fovActive and 120 or 70
end)

local fbActive = false
fbBtn.MouseButton1Click:Connect(function()
	fbActive = not fbActive
	ChangerEtat(fbBtn, fbStroke, fbBadge, fbActive, "Fullbright")
	Lighting.Brightness = fbActive and 3 or 2
	Lighting.ClockTime = fbActive and 14 or 12
	Lighting.GlobalShadows = not fbActive
end)

tpBtn.MouseButton1Click:Connect(function()
	local bp = joueurLocal:FindFirstChildOfClass("Backpack")
	if bp and not bp:FindFirstChild("TP Tool Omni") then
		local tool = Instance.new("Tool", bp)
		tool.Name = "TP Tool Omni"
		tool.RequiresHandle = false
		tool.Activated:Connect(function()
			if joueurLocal.Character and joueurLocal.Character:FindFirstChild("HumanoidRootPart") then
				joueurLocal.Character.HumanoidRootPart.CFrame = CFrame.new(mouse.Hit.Position + Vector3.new(0, 3.5, 0))
			end
		end)
	end
	ChangerEtat(tpBtn, tpStroke, tpBadge, true, "TP Tool Obtenu")
	task.wait(1)
	ChangerEtat(tpBtn, tpStroke, tpBadge, false, "TP Tool Ready")
end)

-- ============================================================================
-- 4. ANIMATION D'OUVERTURE ET BINDINGS
-- ============================================================================
local tailleComplete = UDim2.new(0, 520, 0, 680)
local tIn = TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
local tOut = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
local enAnimation = false

local function BasculerAffichage()
	if enAnimation then return end
	enAnimation = true

	if not mainFrame.Visible then
		mainFrame.Size = UDim2.new(0, 0, 0, 0)
		mainFrame.Visible = true
		TweenService:Create(blur, tIn, {Size = 22}):Play()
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
