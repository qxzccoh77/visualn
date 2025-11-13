-- Legit in-game UI sequence (NOT for exploits)
-- Includes a default procedural purple "galaxy" + optional image overlay
-- Flow:
--   Run 1 -> "Didn't Follow" + Reload (8s cooldown)
--   Reload -> Run 2 -> "Thank you for following!" then auto-dismiss

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local guiParent = player:WaitForChild("PlayerGui")

-- ======= STYLE / SETTINGS =======
local POP_SIZE = UDim2.new(0, 360, 0, 160)
local POP_CORNER_RADIUS = UDim.new(0, 14)
local POP_ANIM_TIME = 0.28
local GALAXY_IMAGE = ""  -- leave blank to use procedural galaxy

-- ======= UTIL =======
local function cleanup(name)
	for _,v in ipairs(guiParent:GetChildren()) do
		if v.Name == name then v:Destroy() end
	end
end

local function getSequenceCount()
	local cnt = player:FindFirstChild("PopupSequenceCount")
	if not cnt then
		cnt = Instance.new("IntValue")
		cnt.Name = "PopupSequenceCount"
		cnt.Value = 0
		cnt.Parent = player
	end
	return cnt
end

-- Procedural starfield
local function createStarfield(parent, starCount)
	local starLayer = Instance.new("Frame")
	starLayer.Name = "Starfield"
	starLayer.BackgroundTransparency = 1
	starLayer.Size = UDim2.new(1, 0, 1, 0)
	starLayer.ZIndex = 1
	starLayer.ClipsDescendants = true
	starLayer.Parent = parent

	local function spawnStars()
		for i = 1, starCount do
			local s = Instance.new("Frame")
			s.BackgroundColor3 = Color3.fromRGB(255,255,255)
			s.BackgroundTransparency = math.random(30,70)/100
			s.BorderSizePixel = 0
			local sizePx = math.random(1,2)
			s.Size = UDim2.fromOffset(sizePx, sizePx)
			s.Position = UDim2.new(math.random(), 0, math.random(), 0)
			s.ZIndex = 1
			s.Parent = starLayer
			local c = Instance.new("UICorner")
			c.CornerRadius = UDim.new(1,0)
			c.Parent = s

			task.spawn(function()
				while s.Parent do
					local t = TweenService:Create(
						s,
						TweenInfo.new(math.random(2,5), Enum.EasingStyle.Sine, Enum.EasingDirection.InOut),
						{BackgroundTransparency = math.random(20,80)/100}
					)
					t:Play(); t.Completed:Wait()
				end
			end)
		end
	end

	task.defer(spawnStars)
	return starLayer
end

-- Popup builder
local function createPopup(name)
	cleanup(name)
	local screenGui = Instance.new("ScreenGui")
	screenGui.Name = name
	screenGui.IgnoreGuiInset = true
	screenGui.ResetOnSpawn = false
	screenGui.DisplayOrder = 1000
	screenGui.Parent = guiParent

	local container = Instance.new("Frame")
	container.Name = "Container"
	container.AnchorPoint = Vector2.new(0.5, 0.5)
	container.Size = POP_SIZE
	container.Position = UDim2.new(0.5, 0, 0.5, 0)
	container.BackgroundColor3 = Color3.fromRGB(20, 12, 32)
	container.BorderSizePixel = 0
	container.ClipsDescendants = true
	container.Parent = screenGui

	local corner = Instance.new("UICorner")
	corner.CornerRadius = POP_CORNER_RADIUS
	corner.Parent = container

	if GALAXY_IMAGE ~= "" then
		local bg = Instance.new("ImageLabel")
		bg.Name = "GalaxyImage"
		bg.BackgroundTransparency = 1
		bg.Image = GALAXY_IMAGE
		bg.ScaleType = Enum.ScaleType.Crop
		bg.Size = UDim2.new(1, 0, 1, 0)
		bg.ZIndex = 0
		bg.Parent = container
	end

	local gradient = Instance.new("UIGradient")
	gradient.Color = ColorSequence.new{
		ColorSequenceKeypoint.new(0, Color3.fromRGB(23, 8, 50)),
		ColorSequenceKeypoint.new(0.4, Color3.fromRGB(88, 54, 145)),
		ColorSequenceKeypoint.new(0.7, Color3.fromRGB(137, 73, 192)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(39, 12, 67))
	}
	gradient.Rotation = 45
	gradient.Parent = container

	if GALAXY_IMAGE == "" then
		createStarfield(container, 80)
	end

	task.spawn(function()
		while gradient.Parent do
			local rot = (gradient.Rotation + 10) % 360
			local t = TweenService:Create(gradient, TweenInfo.new(4, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Rotation = rot})
			t:Play(); t.Completed:Wait()
		end
	end)

	local pad = Instance.new("UIPadding")
	pad.PaddingTop = UDim.new(0, 14)
	pad.PaddingBottom = UDim.new(0, 14)
	pad.PaddingLeft = UDim.new(0, 14)
	pad.PaddingRight = UDim.new(0, 14)
	pad.Parent = container

	local title = Instance.new("TextLabel")
	title.Name = "Title"
	title.AnchorPoint = Vector2.new(0.5, 0)
	title.Position = UDim2.new(0.5, 0, 0, 6)
	title.Size = UDim2.new(1, -16, 0, 30)
	title.BackgroundTransparency = 1
	title.Font = Enum.Font.GothamBold
	title.TextSize = 18
	title.TextColor3 = Color3.fromRGB(240,240,255)
	title.TextXAlignment = Enum.TextXAlignment.Center
	title.ZIndex = 2
	title.Parent = container

	local barOuter = Instance.new("Frame")
	barOuter.Name = "BarOuter"
	barOuter.AnchorPoint = Vector2.new(0.5, 0)
	barOuter.Position = UDim2.new(0.5, 0, 0, 70)
	barOuter.Size = UDim2.new(0.88, 0, 0, 18)
	barOuter.BackgroundColor3 = Color3.fromRGB(12,12,22)
	barOuter.BackgroundTransparency = 0.55
	barOuter.BorderSizePixel = 0
	barOuter.ZIndex = 2
	barOuter.Parent = container

	local outerCorner = Instance.new("UICorner")
	outerCorner.CornerRadius = UDim.new(0, 9)
	outerCorner.Parent = barOuter

	local barInner = Instance.new("Frame")
	barInner.Name = "BarInner"
	barInner.AnchorPoint = Vector2.new(0, 0)
	barInner.Size = UDim2.new(0, 0, 1, 0)
	barInner.BackgroundColor3 = Color3.fromRGB(170, 120, 255)
	barInner.BorderSizePixel = 0
	barInner.ZIndex = 3
	barInner.Parent = barOuter

	local innerCorner = Instance.new("UICorner")
	innerCorner.CornerRadius = UDim.new(0, 9)
	innerCorner.Parent = barInner

	local footer = Instance.new("Frame")
	footer.Name = "Footer"
	footer.AnchorPoint = Vector2.new(0.5, 1)
	footer.Position = UDim2.new(0.5, 0, 1, -12)
	footer.Size = UDim2.new(1, -28, 0, 36)
	footer.BackgroundTransparency = 1
	footer.ZIndex = 2
	footer.Parent = container

	return screenGui, container, title, barOuter, barInner, footer
end

-- Animations
local function popIn(gui)
	local c = gui:FindFirstChild("Container")
	if not c then return end
	c.Size = UDim2.new(0, math.floor(POP_SIZE.X.Offset * 0.92), 0, math.floor(POP_SIZE.Y.Offset * 0.92))
	local t = TweenInfo.new(POP_ANIM_TIME, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
	TweenService:Create(c, t, {Size = POP_SIZE}):Play()
end

local function popOutAndDestroy(gui, onComplete)
	local c = gui and gui:FindFirstChild("Container")
	if not c then
		if onComplete then onComplete() end
		if gui then gui:Destroy() end
		return
	end
	local t = TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
	local tw = TweenService:Create(c, t, {Size = UDim2.new(0, POP_SIZE.X.Offset * 0.8, 0, POP_SIZE.Y.Offset * 0.8)})
	tw:Play()
	tw.Completed:Connect(function()
		if onComplete then onComplete() end
		gui:Destroy()
	end)
end

local function animateLoadingBar(barInner, seconds, onDone)
	barInner.Size = UDim2.new(0, 0, 1, 0)
	local ti = TweenInfo.new(seconds, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
	local tw = TweenService:Create(barInner, ti, {Size = UDim2.new(1, 0, 1, 0)})
	tw:Play()
	tw.Completed:Connect(function() if onDone then onDone() end end)
end

-- ======= STEPS =======
local function showLoadingScript(nextCallback)
	local gui, _, title, _, barInner = createPopup("Popup_LoadingScript")
	title.Text = "Loading Script"
	popIn(gui)
	local seconds = 4 + math.random()
	task.delay(0.06, function()
		animateLoadingBar(barInner, seconds, function()
			popOutAndDestroy(gui, nextCallback)
		end)
	end)
end

local function showFollowPrompt(nextCallback)
	local gui, _, title, _, _, footer = createPopup("Popup_FollowPrompt")
	title.Text = "Follow Habba_Ethan0 on Roblox!"
	popIn(gui)

	local button = Instance.new("TextButton")
	button.AnchorPoint = Vector2.new(0.5, 0)
	button.Position = UDim2.new(0.5, 0, 0, 0)
	button.Size = UDim2.new(0.5, 0, 1, 0)
	button.Text = "Wait 10s"
	button.Font = Enum.Font.GothamBold
	button.TextSize = 18
	button.TextColor3 = Color3.fromRGB(255,255,255)
	button.BackgroundColor3 = Color3.fromRGB(120,120,120)
	button.BorderSizePixel = 0
	button.AutoButtonColor = false
	button.ZIndex = 3
	button.Parent = footer

	local btnCorner = Instance.new("UICorner")
	btnCorner.CornerRadius = UDim.new(0, 10)
	btnCorner.Parent = button

	local cooldown = 10
	button.Active = false

	task.spawn(function()
		for i = cooldown, 1, -1 do
			button.Text = ("Wait %ds"):format(i)
			task.wait(1)
		end
		button.Text = "Done"
		button.Active = true
		button.AutoButtonColor = true
		button.BackgroundColor3 = Color3.fromRGB(73, 182, 92)
	end)

	button.MouseButton1Click:Connect(function()
		if not button.Active then return end
		popOutAndDestroy(gui, nextCallback)
	end)
end

local function showFinalLoading(onComplete)
	local gui, container, title, _, barInner = createPopup("Popup_FinalLoading")
	title.Text = "Loading Final Touches"
	popIn(gui)
	local seconds = 8 + math.random() * 2
	task.delay(0.06, function()
		animateLoadingBar(barInner, seconds, function()
			local pulse = TweenService:Create(container, TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
				{Size = UDim2.new(0, POP_SIZE.X.Offset * 1.02, 0, POP_SIZE.Y.Offset * 1.02)})
			pulse:Play(); pulse.Completed:Wait()
			popOutAndDestroy(gui, onComplete)
		end)
	end)
end

-- ======= EXTRA POPUPS =======
-- Didn't Follow popup + Reload (8s cooldown)
local function showDidntFollow()
	local gui, _, title, _, _, footer = createPopup("Popup_DidntFollow")
	title.Text = "You didn't follow Habba_Ethan0 on Roblox!"
	popIn(gui)

	local button = Instance.new("TextButton")
	button.AnchorPoint = Vector2.new(0.5, 0)
	button.Position = UDim2.new(0.5, 0, 0, 0)
	button.Size = UDim2.new(0.6, 0, 1, 0)
	button.Font = Enum.Font.GothamBold
	button.TextSize = 18
	button.TextColor3 = Color3.fromRGB(255,255,255)
	button.BackgroundColor3 = Color3.fromRGB(120,120,120) -- disabled gray during cooldown
	button.BorderSizePixel = 0
	button.AutoButtonColor = false
	button.ZIndex = 3
	button.Text = "Wait 8s"
	button.Parent = footer

	local btnCorner = Instance.new("UICorner")
	btnCorner.CornerRadius = UDim.new(0, 10)
	btnCorner.Parent = button

	local cooldown = 8
	button.Active = false
	task.spawn(function()
		for i = cooldown, 1, -1 do
			button.Text = ("Wait %ds"):format(i)
			task.wait(1)
		end
		button.Text = "Reload Script"
		button.Active = true
		button.AutoButtonColor = true
		button.BackgroundColor3 = Color3.fromRGB(60,130,255)
	end)

	button.MouseEnter:Connect(function()
		if not button.Active then return end
		TweenService:Create(button, TweenInfo.new(0.15),
			{BackgroundColor3 = Color3.fromRGB(80,150,255)}):Play()
	end)
	button.MouseLeave:Connect(function()
		if not button.Active then return end
		TweenService:Create(button, TweenInfo.new(0.15),
			{BackgroundColor3 = Color3.fromRGB(60,130,255)}):Play()
	end)

	button.MouseButton1Click:Connect(function()
		if not button.Active then return end
		-- restart the sequence (do NOT reset the run count)
		cleanup("Popup_LoadingScript")
		cleanup("Popup_FollowPrompt")
		cleanup("Popup_FinalLoading")
		cleanup("Popup_DidntFollow")
		popOutAndDestroy(gui, function()
			runSequence()
		end)
	end)
end

-- Thank You popup (auto-dismiss)
local function showThankYou()
	local gui, _, title = createPopup("Popup_ThankYou")
	title.Text = "Thank you for following!"
	popIn(gui)
	-- brief hold then vanish
	task.delay(1.4, function()
		popOutAndDestroy(gui)
	end)
end

-- ======= RUN SEQUENCE =======
function runSequence()
	local cnt = getSequenceCount()
	cnt.Value += 1
	local thisRunIndex = cnt.Value

	showLoadingScript(function()
		showFollowPrompt(function()
			showFinalLoading(function()
				-- After "Final Touches":
				if thisRunIndex == 1 then
					-- first ever run -> show Didn't Follow with Reload
					showDidntFollow()
				else
					-- second run (or later) -> show Thank You and end
					showThankYou()
				end
			end)
		end)
	end)
end

-- only auto-start once per player session
if player and guiParent then
	if not player:FindFirstChild("PopupSequenceRan") then
		local marker = Instance.new("BoolValue")
		marker.Name = "PopupSequenceRan"
		marker.Parent = player
		runSequence()
	end
end
