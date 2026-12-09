--[[
	PACKET LAG - Dark UI (matched to reference image)
	Core lag / CFrame / Active On Steal / config logic kept from original
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RS = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")
local RunService = game:GetService("RunService")

local LP = Players.LocalPlayer
local plr = LP
local CONFIG_FILE = "YoutByimral_Config_V5.json"

-- ========== DARK THEME (image match) ==========
local BG          = Color3.fromRGB(18, 18, 22)
local PANEL       = Color3.fromRGB(28, 28, 34)
local CARD        = Color3.fromRGB(36, 36, 44)
local BTN_DARK    = Color3.fromRGB(48, 48, 56)
local ACCENT      = Color3.fromRGB(70, 130, 255)   -- soft blue for active
local GREEN_ON    = Color3.fromRGB(60, 180, 90)
local RED_OFF     = Color3.fromRGB(200, 60, 70)
local TEXT        = Color3.fromRGB(245, 245, 250)
local DIM         = Color3.fromRGB(160, 160, 175)
local STROKE_COL  = Color3.fromRGB(55, 55, 65)
local WHITE       = Color3.fromRGB(255, 255, 255)

local function corner(o, r)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, r)
	c.Parent = o
	return c
end

local function stroke(o, col, th, tr)
	local s = Instance.new("UIStroke")
	s.Color = col or STROKE_COL
	s.Thickness = th or 1
	s.Transparency = tr or 0.3
	s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	s.Parent = o
	return s
end

local function label(parent, text, x, y, w, size, color, font)
	local l = Instance.new("TextLabel")
	l.BackgroundTransparency = 1
	l.Position = UDim2.fromOffset(x, y)
	l.Size = w
	l.Text = text
	l.Font = font or Enum.Font.GothamBold
	l.TextSize = size
	l.TextColor3 = color or TEXT
	l.TextXAlignment = Enum.TextXAlignment.Left
	l.ZIndex = 3
	l.Parent = parent
	return l
end

-- Cleanup old instances
pcall(function()
	local pg = LP:FindFirstChild("PlayerGui")
	if pg then
		for _, n in ipairs({"VynxPacketLagger", "ViolettePacketLagger", "BlindPacketLagger", "PacketLagDark"}) do
			local old = pg:FindFirstChild(n)
			if old then old:Destroy() end
		end
	end
	if gethui then
		for _, g in ipairs(gethui():GetChildren()) do
			if g.Name == "VynxPacketLagger" or g.Name == "ViolettePacketLagger" or g.Name == "PacketLagDark" then
				g:Destroy()
			end
		end
	end
end)

local gui = Instance.new("ScreenGui")
gui.Name = "PacketLagDark"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.DisplayOrder = 999
pcall(function() if gethui then gui.Parent = gethui() end end)
if not gui.Parent then gui.Parent = LP:WaitForChild("PlayerGui") end

-- Dimensions (compact like the image)
local W = 320
local H = 340
local UI_SCALE = 0.95
local uiLocked = false

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.fromOffset(W, H)
Main.Position = UDim2.new(0, 16, 0.5, -H * UI_SCALE / 2)
Main.BackgroundColor3 = BG
Main.BorderSizePixel = 0
Main.ClipsDescendants = true
Main.Active = true
Main.Parent = gui

local mainScale = Instance.new("UIScale")
mainScale.Scale = UI_SCALE
mainScale.Parent = Main
corner(Main, 16)
stroke(Main, Color3.fromRGB(50, 50, 60), 1.2, 0.2)

-- Background image (asset 101465728553785)
local bgImg = Instance.new("ImageLabel")
bgImg.Name = "Background"
bgImg.Size = UDim2.new(1, 0, 1, 0)
bgImg.BackgroundTransparency = 1
bgImg.Image = "rbxassetid://101465728553785"
bgImg.ScaleType = Enum.ScaleType.Crop
bgImg.ImageTransparency = 0.15
bgImg.ZIndex = 0
bgImg.Parent = Main
corner(bgImg, 16)

-- dark wash so text stays readable over the bg
local bgWash = Instance.new("Frame")
bgWash.Size = UDim2.new(1, 0, 1, 0)
bgWash.BackgroundColor3 = Color3.fromRGB(12, 12, 16)
bgWash.BackgroundTransparency = 0.45
bgWash.BorderSizePixel = 0
bgWash.ZIndex = 1
bgWash.Parent = Main
corner(bgWash, 16)

-- ========== HEADER ==========
local header = Instance.new("Frame")
header.Name = "Header"
header.Size = UDim2.new(1, 0, 0, 42)
header.BackgroundTransparency = 1
header.ZIndex = 4
header.Parent = Main

-- Logo image in place of "PACKET LAG" text (asset 139811030134663)
local titleImg = Instance.new("ImageLabel")
titleImg.Name = "TitleLogo"
titleImg.BackgroundTransparency = 1
titleImg.Position = UDim2.fromOffset(12, 6)
titleImg.Size = UDim2.fromOffset(150, 30)
titleImg.Image = "rbxassetid://139811030134663"
titleImg.ScaleType = Enum.ScaleType.Fit
titleImg.ZIndex = 5
titleImg.Parent = header

-- LOCK button (top right)
local lockBtn = Instance.new("TextButton")
lockBtn.Size = UDim2.fromOffset(62, 26)
lockBtn.Position = UDim2.new(1, -74, 0, 8)
lockBtn.BackgroundColor3 = BTN_DARK
lockBtn.Text = "LOCK"
lockBtn.Font = Enum.Font.GothamBold
lockBtn.TextSize = 11
lockBtn.TextColor3 = DIM
lockBtn.AutoButtonColor = false
lockBtn.ZIndex = 5
lockBtn.Parent = header
corner(lockBtn, 8)
stroke(lockBtn, STROKE_COL, 1, 0.35)

local function paintLock()
	if uiLocked then
		lockBtn.Text = "LOCKED"
		lockBtn.TextColor3 = Color3.fromRGB(255, 180, 80)
		lockBtn.BackgroundColor3 = Color3.fromRGB(55, 45, 30)
	else
		lockBtn.Text = "LOCK"
		lockBtn.TextColor3 = DIM
		lockBtn.BackgroundColor3 = BTN_DARK
	end
end

-- MINIMIZE button (just left of LOCK)
local minBtn = Instance.new("TextButton")
minBtn.Name = "MinimizeBtn"
minBtn.Size = UDim2.fromOffset(26, 26)
minBtn.Position = UDim2.new(1, -108, 0, 8)
minBtn.BackgroundColor3 = BTN_DARK
minBtn.Text = "−"
minBtn.Font = Enum.Font.GothamBlack
minBtn.TextSize = 16
minBtn.TextColor3 = DIM
minBtn.AutoButtonColor = false
minBtn.ZIndex = 5
minBtn.Parent = header
corner(minBtn, 8)
stroke(minBtn, STROKE_COL, 1, 0.35)

-- ========== BIG ACTIVATE BUTTON ==========
local StartBtn = Instance.new("TextButton")
StartBtn.Name = "StartBtn"
StartBtn.Position = UDim2.fromOffset(14, 52)
StartBtn.Size = UDim2.new(1, -28, 0, 48)
StartBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
StartBtn.BorderSizePixel = 0
StartBtn.Text = "ATIVAR"
StartBtn.Font = Enum.Font.GothamBlack
StartBtn.TextSize = 18
StartBtn.TextColor3 = TEXT
StartBtn.AutoButtonColor = false
StartBtn.ZIndex = 4
StartBtn.Parent = Main
corner(StartBtn, 12)
stroke(StartBtn, Color3.fromRGB(70, 70, 85), 1.2, 0.25)

-- ========== KEYBIND ROW ==========
local keyRow = Instance.new("Frame")
keyRow.Position = UDim2.fromOffset(14, 112)
keyRow.Size = UDim2.new(1, -28, 0, 36)
keyRow.BackgroundColor3 = CARD
keyRow.BorderSizePixel = 0
keyRow.ZIndex = 3
keyRow.Parent = Main
corner(keyRow, 10)
stroke(keyRow, STROKE_COL, 1, 0.4)

label(keyRow, "TECLA: ATIVAR / DESATIVAR PACKET", 12, 9, UDim2.new(1, -90, 0, 18), 11, DIM, Enum.Font.GothamMedium)

local KeyBtn = Instance.new("TextButton")
KeyBtn.Size = UDim2.fromOffset(42, 26)
KeyBtn.Position = UDim2.new(1, -52, 0, 5)
KeyBtn.BackgroundColor3 = BTN_DARK
KeyBtn.Text = "V"
KeyBtn.Font = Enum.Font.GothamBlack
KeyBtn.TextSize = 14
KeyBtn.TextColor3 = TEXT
KeyBtn.AutoButtonColor = false
KeyBtn.ZIndex = 5
KeyBtn.Parent = keyRow
corner(KeyBtn, 8)
stroke(KeyBtn, STROKE_COL, 1, 0.35)

-- ========== BOTTOM CONTENT (two columns) ==========
local contentY = 160

-- LEFT CARD: Power + Active On Steal
local leftCard = Instance.new("Frame")
leftCard.Position = UDim2.fromOffset(14, contentY)
leftCard.Size = UDim2.new(0.5, -20, 0, 160)
leftCard.BackgroundColor3 = CARD
leftCard.BorderSizePixel = 0
leftCard.ZIndex = 3
leftCard.Parent = Main
corner(leftCard, 12)
stroke(leftCard, STROKE_COL, 1, 0.4)

-- Power section
label(leftCard, "Power", 12, 10, UDim2.fromOffset(80, 18), 13, TEXT)

local powerRow = Instance.new("Frame")
powerRow.Size = UDim2.fromOffset(120, 30)
powerRow.Position = UDim2.fromOffset(12, 36)
powerRow.BackgroundTransparency = 1
powerRow.ZIndex = 4
powerRow.Parent = leftCard

local minusBtn = Instance.new("TextButton")
minusBtn.Size = UDim2.fromOffset(28, 28)
minusBtn.Position = UDim2.fromOffset(0, 1)
minusBtn.BackgroundColor3 = BTN_DARK
minusBtn.Text = "−"
minusBtn.Font = Enum.Font.GothamBlack
minusBtn.TextSize = 16
minusBtn.TextColor3 = TEXT
minusBtn.AutoButtonColor = false
minusBtn.ZIndex = 5
minusBtn.Parent = powerRow
corner(minusBtn, 8)

local PowerBox = Instance.new("TextBox")
PowerBox.Position = UDim2.fromOffset(32, 1)
PowerBox.Size = UDim2.fromOffset(56, 28)
PowerBox.BackgroundColor3 = BTN_DARK
PowerBox.Text = "40k"
PowerBox.Font = Enum.Font.GothamBlack
PowerBox.TextSize = 13
PowerBox.TextColor3 = TEXT
PowerBox.TextXAlignment = Enum.TextXAlignment.Center
PowerBox.ClearTextOnFocus = false
PowerBox.ZIndex = 5
PowerBox.Parent = powerRow
corner(PowerBox, 8)

local plusBtn = Instance.new("TextButton")
plusBtn.Size = UDim2.fromOffset(28, 28)
plusBtn.Position = UDim2.fromOffset(92, 1)
plusBtn.BackgroundColor3 = BTN_DARK
plusBtn.Text = "+"
plusBtn.Font = Enum.Font.GothamBlack
plusBtn.TextSize = 16
plusBtn.TextColor3 = TEXT
plusBtn.AutoButtonColor = false
plusBtn.ZIndex = 5
plusBtn.Parent = powerRow
corner(plusBtn, 8)

-- Active On Steal
label(leftCard, "Active On Steal", 12, 80, UDim2.new(1, -24, 0, 18), 12, DIM, Enum.Font.GothamMedium)

local stealTrack = Instance.new("TextButton")
stealTrack.Size = UDim2.fromOffset(42, 24)
stealTrack.Position = UDim2.fromOffset(12, 108)
stealTrack.BackgroundColor3 = BTN_DARK
stealTrack.Text = ""
stealTrack.AutoButtonColor = false
stealTrack.ZIndex = 5
stealTrack.Parent = leftCard
corner(stealTrack, 12)

local stealKnob = Instance.new("Frame")
stealKnob.Size = UDim2.fromOffset(18, 18)
stealKnob.Position = UDim2.fromOffset(3, 3)
stealKnob.BackgroundColor3 = WHITE
stealKnob.ZIndex = 6
stealKnob.Parent = stealTrack
corner(stealKnob, 9)

-- RIGHT CARD: CFRAME TP (more vertical spacing)
local rightCard = Instance.new("Frame")
rightCard.Position = UDim2.new(0.5, 6, 0, contentY)
rightCard.Size = UDim2.new(0.5, -20, 0, 160)
rightCard.BackgroundColor3 = CARD
rightCard.BorderSizePixel = 0
rightCard.ZIndex = 3
rightCard.Parent = Main
corner(rightCard, 12)
stroke(rightCard, STROKE_COL, 1, 0.4)

label(rightCard, "CFRAME TP", 12, 6, UDim2.fromOffset(100, 14), 11, DIM, Enum.Font.GothamMedium)

-- CFrame Active toggle (more space from title)
label(rightCard, "CFrame Active", 12, 28, UDim2.fromOffset(78, 22), 11, TEXT)

local cfTrack = Instance.new("TextButton")
cfTrack.Size = UDim2.fromOffset(40, 22)
cfTrack.Position = UDim2.new(1, -52, 0, 28)
cfTrack.BackgroundColor3 = BTN_DARK
cfTrack.Text = ""
cfTrack.AutoButtonColor = false
cfTrack.ZIndex = 5
cfTrack.Parent = rightCard
corner(cfTrack, 11)

local cfKnob = Instance.new("Frame")
cfKnob.Size = UDim2.fromOffset(16, 16)
cfKnob.Position = UDim2.fromOffset(3, 3)
cfKnob.BackgroundColor3 = WHITE
cfKnob.ZIndex = 6
cfKnob.Parent = cfTrack
corner(cfKnob, 8)

-- Stud (more gap below Active)
label(rightCard, "Stud", 12, 60, UDim2.fromOffset(40, 20), 12, TEXT)
local StudBox = Instance.new("TextBox")
StudBox.Size = UDim2.fromOffset(68, 24)
StudBox.Position = UDim2.new(1, -80, 0, 58)
StudBox.BackgroundColor3 = BTN_DARK
StudBox.Text = "8"
StudBox.Font = Enum.Font.GothamBold
StudBox.TextSize = 12
StudBox.TextColor3 = TEXT
StudBox.TextXAlignment = Enum.TextXAlignment.Center
StudBox.ClearTextOnFocus = false
StudBox.ZIndex = 5
StudBox.Parent = rightCard
corner(StudBox, 8)

-- Time
label(rightCard, "Time", 12, 94, UDim2.fromOffset(40, 20), 12, TEXT)
local TimeBox = Instance.new("TextBox")
TimeBox.Size = UDim2.fromOffset(68, 24)
TimeBox.Position = UDim2.new(1, -80, 0, 92)
TimeBox.BackgroundColor3 = BTN_DARK
TimeBox.Text = "0.15"
TimeBox.Font = Enum.Font.GothamBold
TimeBox.TextSize = 12
TimeBox.TextColor3 = TEXT
TimeBox.TextXAlignment = Enum.TextXAlignment.Center
TimeBox.ClearTextOnFocus = false
TimeBox.ZIndex = 5
TimeBox.Parent = rightCard
corner(TimeBox, 8)

-- Key
label(rightCard, "Key", 12, 128, UDim2.fromOffset(40, 20), 12, TEXT)
local CFKeyBtn = Instance.new("TextButton")
CFKeyBtn.Size = UDim2.fromOffset(68, 24)
CFKeyBtn.Position = UDim2.new(1, -80, 0, 126)
CFKeyBtn.BackgroundColor3 = BTN_DARK
CFKeyBtn.Text = "C"
CFKeyBtn.Font = Enum.Font.GothamBold
CFKeyBtn.TextSize = 12
CFKeyBtn.TextColor3 = TEXT
CFKeyBtn.AutoButtonColor = false
CFKeyBtn.ZIndex = 5
CFKeyBtn.Parent = rightCard
corner(CFKeyBtn, 8)

-- ========== MINIMIZE (compact: header + ATIVAR only) ==========
local MIN_H = 116
local uiMinimized = false

local function setMinimized(state)
	uiMinimized = state
	local tw = TweenService:Create(
		Main,
		TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
		{ Size = UDim2.fromOffset(W, state and MIN_H or H) }
	)
	tw:Play()
	keyRow.Visible = not state
	leftCard.Visible = not state
	rightCard.Visible = not state
	minBtn.Text = state and "+" or "−"
end

-- ========== STATE & LOGIC (original core) ==========
local lagging = false
local lagThread = nil
local intensity = 40000
local toggleKey = Enum.KeyCode.V
local toggleKeyName = "V"
local listeningForKey = false
local Event

local cfg = { autoBrainrot = false }
local brainrotMode = false
local lastBrainrotState = false
local manualOverride = false

local cframeEnabled = false
local cframeStud = 8
local cframeTime = 0.15
local cframeKey = Enum.KeyCode.C
local cframeKeyName = "C"
local listeningForCFrameKey = false

local function parsePower(v)
	if type(v) == "string" then
		local raw = v:lower():gsub("%s+", "")
		local k = raw:match("^([%d%.]+)k$")
		if k then return tonumber(k) and tonumber(k) * 1000 end
	end
	return tonumber(v)
end

local function formatPower(v)
	if v >= 1000 and v % 1000 == 0 then
		return tostring(math.floor(v / 1000)) .. "k"
	end
	return tostring(v)
end

local function clampPower(v)
	v = parsePower(v)
	if not v then return intensity end
	return math.clamp(math.floor(v), 1000, 1000000)
end

local function updatePower()
	intensity = clampPower(PowerBox.Text)
	PowerBox.Text = formatPower(intensity)
end

local function applyKeybind(name)
	toggleKeyName = name or "V"
	local ok, key = pcall(function() return Enum.KeyCode[toggleKeyName] end)
	toggleKey = (ok and key) or Enum.KeyCode.V
	KeyBtn.Text = toggleKeyName
end

local function applyCFrameKeybind(name)
	cframeKeyName = name or "C"
	local ok, key = pcall(function() return Enum.KeyCode[cframeKeyName] end)
	cframeKey = (ok and key) or Enum.KeyCode.C
	CFKeyBtn.Text = cframeKeyName
end

local function updateCFrameInputs()
	local s = tonumber(StudBox.Text)
	if s and s > 0 then
		cframeStud = math.clamp(s, 0.1, 500)
	end
	StudBox.Text = tostring(cframeStud)

	local t = tonumber(TimeBox.Text)
	if t and t >= 0.01 then
		cframeTime = math.clamp(t, 0.01, 60)
	end
	TimeBox.Text = tostring(cframeTime)
end

-- Find remote event (same as original)
task.spawn(function()
	local ok1, net1 = pcall(function()
		local pkgs = RS:WaitForChild("Packages", 5)
		return pkgs and pkgs:WaitForChild("Net", 5)
	end)
	if ok1 and net1 then
		local kids = net1:GetChildren()
		Event = kids[6]
		if Event then return end
	end

	local tries = 0
	local pkgs
	while tries < 10 do
		local ok, found = pcall(function()
			return RS:FindFirstChild("Packages")
		end)
		if ok and found then
			pkgs = found
			break
		end
		tries = tries + 1
		task.wait(0.5)
	end
	if not pkgs then return end
	local netObj = pkgs:FindFirstChild("Net")
	if not netObj then
		task.wait(5)
		netObj = pkgs:FindFirstChild("Net")
	end
	if not netObj then return end
	local ok2, found2 = pcall(function()
		return netObj:GetChildren()[230]
	end)
	if ok2 then
		Event = found2
	end
end)

local function paintActivate()
	if lagging then
		StartBtn.Text = "DESATIVAR"
		StartBtn.BackgroundColor3 = RED_OFF
		StartBtn.TextColor3 = WHITE
	else
		StartBtn.Text = "ATIVAR"
		StartBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
		StartBtn.TextColor3 = TEXT
	end
end

local function paintSteal()
	TweenService:Create(stealKnob, TweenInfo.new(0.15), {
		Position = cfg.autoBrainrot and UDim2.fromOffset(21, 3) or UDim2.fromOffset(3, 3)
	}):Play()
	stealTrack.BackgroundColor3 = cfg.autoBrainrot and GREEN_ON or BTN_DARK
end

local function paintCFrame()
	TweenService:Create(cfKnob, TweenInfo.new(0.15), {
		Position = cframeEnabled and UDim2.fromOffset(21, 3) or UDim2.fromOffset(3, 3)
	}):Play()
	cfTrack.BackgroundColor3 = cframeEnabled and ACCENT or BTN_DARK
end

local function startLagging()
	if lagging then return end
	updatePower()
	lagging = true
	paintActivate()

	local payload = table.create(intensity, function() end)

	lagThread = task.spawn(function()
		while lagging do
			if Event then
				pcall(function() Event:FireServer(payload) end)
			end
			task.wait(0.05)
		end
	end)
end

local function stopLagging()
	if not lagging then return end
	lagging = false
	if lagThread then pcall(task.cancel, lagThread); lagThread = nil end
	paintActivate()
end

local function flipLag(state)
	if state then
		startLagging()
	else
		stopLagging()
	end
end

-- Active On Steal (brainrot) loop
RunService.Heartbeat:Connect(function()
	if not cfg.autoBrainrot then
		if brainrotMode then brainrotMode = false; lastBrainrotState = false end
		return
	end
	local char = plr.Character
	if not char then return end
	local hum = char:FindFirstChild("Humanoid")
	if not hum then return end
	local hasBrainrot = hum.WalkSpeed < 25
	if hasBrainrot and not lastBrainrotState then
		brainrotMode = true
		lastBrainrotState = true
		manualOverride = false
		flipLag(true)
	elseif not hasBrainrot and lastBrainrotState then
		brainrotMode = false
		lastBrainrotState = false
		manualOverride = false
		flipLag(false)
	end
end)

-- CFrame TP loop (only while lagging + moving)
task.spawn(function()
	while gui.Parent do
		if cframeEnabled and lagging then
			local char = LP.Character
			local hrp = char and char:FindFirstChild("HumanoidRootPart")
			local hum = char and char:FindFirstChildOfClass("Humanoid")
			if hrp and hum and hum.Health > 0 and hum.MoveDirection.Magnitude > 0.05 then
				local moveDir = hum.MoveDirection.Unit
				hrp.CFrame = hrp.CFrame + (moveDir * cframeStud)
			end
			task.wait(cframeTime)
		else
			task.wait(0.05)
		end
	end
end)

-- Config save / load
local function saveConfig()
	updatePower()
	updateCFrameInputs()
	pcall(function()
		if writefile then
			writefile(CONFIG_FILE, HttpService:JSONEncode({
				Power = intensity,
				Keybind = toggleKeyName,
				CFrameKeybind = cframeKeyName,
				CFrameEnabled = cframeEnabled,
				CFrameStud = cframeStud,
				CFrameTime = cframeTime,
				UIWidth = W,
				UIHeight = H,
				ActiveOnSteal = cfg.autoBrainrot,
				Locked = uiLocked,
				MainPosition = {
					XScale = Main.Position.X.Scale,
					XOffset = Main.Position.X.Offset,
					YScale = Main.Position.Y.Scale,
					YOffset = Main.Position.Y.Offset
				}
			}))
		end
	end)
end

local function loadConfig()
	if not (readfile and isfile and isfile(CONFIG_FILE)) then return end
	local ok, saved = pcall(function() return HttpService:JSONDecode(readfile(CONFIG_FILE)) end)
	if not (ok and type(saved) == "table") then return end

	if tonumber(saved.Power) then
		intensity = clampPower(saved.Power)
		PowerBox.Text = formatPower(intensity)
	end
	if type(saved.Keybind) == "string" and saved.Keybind ~= "" then
		applyKeybind(saved.Keybind)
	end
	if type(saved.CFrameKeybind) == "string" and saved.CFrameKeybind ~= "" then
		applyCFrameKeybind(saved.CFrameKeybind)
	end
	if type(saved.CFrameEnabled) == "boolean" then
		cframeEnabled = saved.CFrameEnabled
	end
	if tonumber(saved.CFrameStud) then
		cframeStud = saved.CFrameStud
		StudBox.Text = tostring(cframeStud)
	end
	if tonumber(saved.CFrameTime) then
		cframeTime = saved.CFrameTime
		TimeBox.Text = tostring(cframeTime)
	end
	if type(saved.ActiveOnSteal) == "boolean" then
		cfg.autoBrainrot = saved.ActiveOnSteal
	end
	if type(saved.Locked) == "boolean" then
		uiLocked = saved.Locked
	end
	if saved.MainPosition then
		Main.Position = UDim2.new(
			saved.MainPosition.XScale or 0,
			saved.MainPosition.XOffset or 16,
			saved.MainPosition.YScale or 0.5,
			saved.MainPosition.YOffset or (-H * UI_SCALE / 2)
		)
	end
end

-- Connections
minusBtn.MouseButton1Click:Connect(function()
	intensity = clampPower(intensity - 1000)
	PowerBox.Text = formatPower(intensity)
	saveConfig()
end)

plusBtn.MouseButton1Click:Connect(function()
	intensity = clampPower(intensity + 1000)
	PowerBox.Text = formatPower(intensity)
	saveConfig()
end)

PowerBox.FocusLost:Connect(function()
	updatePower()
	saveConfig()
end)

StudBox.FocusLost:Connect(function()
	updateCFrameInputs()
	saveConfig()
end)

TimeBox.FocusLost:Connect(function()
	updateCFrameInputs()
	saveConfig()
end)

StartBtn.MouseButton1Click:Connect(function()
	manualOverride = true
	if lagging then stopLagging() else startLagging() end
end)

KeyBtn.MouseButton1Click:Connect(function()
	listeningForKey = true
	listeningForCFrameKey = false
	KeyBtn.Text = "..."
end)

CFKeyBtn.MouseButton1Click:Connect(function()
	listeningForCFrameKey = true
	listeningForKey = false
	CFKeyBtn.Text = "..."
end)

cfTrack.MouseButton1Click:Connect(function()
	cframeEnabled = not cframeEnabled
	paintCFrame()
	saveConfig()
end)

stealTrack.MouseButton1Click:Connect(function()
	cfg.autoBrainrot = not cfg.autoBrainrot
	paintSteal()
	saveConfig()
end)

lockBtn.MouseButton1Click:Connect(function()
	uiLocked = not uiLocked
	paintLock()
	saveConfig()
end)

minBtn.MouseButton1Click:Connect(function()
	setMinimized(not uiMinimized)
end)

UIS.InputBegan:Connect(function(input, gpe)
	if listeningForKey then
		if input.UserInputType == Enum.UserInputType.Keyboard then
			listeningForKey = false
			applyKeybind(input.KeyCode.Name)
			saveConfig()
		end
		return
	end
	if listeningForCFrameKey then
		if input.UserInputType == Enum.UserInputType.Keyboard then
			listeningForCFrameKey = false
			applyCFrameKeybind(input.KeyCode.Name)
			saveConfig()
		end
		return
	end
	if gpe then return end

	if input.KeyCode == toggleKey then
		manualOverride = true
		if lagging then stopLagging() else startLagging() end
	end

	if input.KeyCode == cframeKey then
		cframeEnabled = not cframeEnabled
		paintCFrame()
		saveConfig()
	end
end)

-- Drag
local function makeDrag(handle, target)
	local dragging, dragStart, startPos
	handle.InputBegan:Connect(function(input)
		if uiLocked then return end
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = target.Position
		end
	end)
	UIS.InputChanged:Connect(function(input)
		if not dragging then return end
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			local d = input.Position - dragStart
			target.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
		end
	end)
	UIS.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			if dragging then
				dragging = false
				saveConfig()
			end
		end
	end)
end
makeDrag(header, Main)

gui.Destroying:Connect(saveConfig)

-- Init
loadConfig()
paintActivate()
paintSteal()
paintCFrame()
paintLock()

print("Packet Lag Dark UI loaded")
