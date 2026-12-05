local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local SoundService = game:GetService("SoundService")

local player = Players.LocalPlayer
local gui = script.Parent
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true

local ALLOWED_USER_IDS = {
	[1878201509] = true,
}

local isAdmin = ALLOWED_USER_IDS[player.UserId] == true

for _, child in ipairs(gui:GetChildren()) do
	if child ~= script then
		child:Destroy()
	end
end

local alertEvent = ReplicatedStorage:FindFirstChild("AlertEvent")
if not alertEvent and isAdmin then
	pcall(function()
		alertEvent = Instance.new("RemoteEvent")
		alertEvent.Name = "AlertEvent"
		alertEvent.Parent = ReplicatedStorage
	end)
end

local kickEvent = ReplicatedStorage:FindFirstChild("AdminKickEvent")
if not kickEvent and isAdmin then
	pcall(function()
		kickEvent = Instance.new("RemoteEvent")
		kickEvent.Name = "AdminKickEvent"
		kickEvent.Parent = ReplicatedStorage
	end)
end

-- صفارات الإنذار: تستمر بعد كل إنذار وتطفي وتختفي عند "زوال الخطر"
local SIREN_ID = "rbxassetid://9114221580"

local sirenSound = SoundService:FindFirstChild("EmergencySirenLoop") or Instance.new("Sound")
sirenSound.Name = "EmergencySirenLoop"
sirenSound.SoundId = SIREN_ID
sirenSound.Looped = true
sirenSound.Volume = 0
sirenSound.PlaybackSpeed = 1.02
sirenSound.Parent = SoundService

local sirenMaxSound = SoundService:FindFirstChild("EmergencySirenMaxLoop") or Instance.new("Sound")
sirenMaxSound.Name = "EmergencySirenMaxLoop"
sirenMaxSound.SoundId = SIREN_ID
sirenMaxSound.Looped = true
sirenMaxSound.Volume = 0
sirenMaxSound.PlaybackSpeed = 1.15
sirenMaxSound.Parent = SoundService

local sirenPulseSound = SoundService:FindFirstChild("EmergencySirenPulseLoop") or Instance.new("Sound")
sirenPulseSound.Name = "EmergencySirenPulseLoop"
sirenPulseSound.SoundId = SIREN_ID
sirenPulseSound.Looped = true
sirenPulseSound.Volume = 0
sirenPulseSound.PlaybackSpeed = 0.94
sirenPulseSound.Parent = SoundService

local function stopAllSirens()
	pcall(function()
		sirenSound.Volume = 0
		sirenMaxSound.Volume = 0
		sirenPulseSound.Volume = 0
		sirenSound:Stop()
		sirenMaxSound:Stop()
		sirenPulseSound:Stop()
	end)
end

local function startSiren(isMax)
	pcall(function()
		sirenSound.Volume = isMax and 4.0 or 2.2
		sirenPulseSound.Volume = isMax and 3.5 or 1.6
		if not sirenSound.IsPlaying then
			sirenSound:Play()
		end
		if not sirenPulseSound.IsPlaying then
			sirenPulseSound:Play()
		end

		if isMax then
			sirenMaxSound.Volume = 4.0
			if not sirenMaxSound.IsPlaying then
				sirenMaxSound:Play()
			end
		else
			sirenMaxSound.Volume = 0
			sirenMaxSound:Stop()
		end
	end)
end

-- 1) زر الإنذار على اليسار وتحته مربع الإدارة
local toggleBtn = Instance.new("ImageButton")
toggleBtn.Name = "ToggleBtn"
toggleBtn.Size = UDim2.new(0, 148, 0, 58)
toggleBtn.Position = UDim2.new(0, 14, 0.34, 0)
toggleBtn.BackgroundColor3 = Color3.fromRGB(35, 38, 45)
toggleBtn.Image = "rbxassetid://73929008969565"
toggleBtn.ScaleType = Enum.ScaleType.Fit
toggleBtn.Visible = isAdmin
toggleBtn.ZIndex = 20
toggleBtn.Parent = gui

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 10)
toggleCorner.Parent = toggleBtn

local toggleBadge = Instance.new("TextLabel")
toggleBadge.Size = UDim2.new(1, -8, 0, 20)
toggleBadge.Position = UDim2.new(0, 4, 1, -22)
toggleBadge.BackgroundColor3 = Color3.fromRGB(18, 20, 24)
toggleBadge.BackgroundTransparency = 0.25
toggleBadge.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleBadge.Font = Enum.Font.GothamBold
toggleBadge.TextSize = 12
toggleBadge.Text = "إنذار | ALERT"
toggleBadge.ZIndex = 21
toggleBadge.Parent = toggleBtn

local badgeCorner = Instance.new("UICorner")
badgeCorner.CornerRadius = UDim.new(0, 5)
badgeCorner.Parent = toggleBadge

local adminBtn = Instance.new("TextButton")
adminBtn.Name = "AdminToggleBtn"
adminBtn.Size = UDim2.new(0, 148, 0, 44)
adminBtn.Position = UDim2.new(0, 14, 0.34, 66)
adminBtn.BackgroundColor3 = Color3.fromRGB(36, 48, 70)
adminBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
adminBtn.Font = Enum.Font.GothamBold
adminBtn.TextSize = 15
adminBtn.Text = "مربع الإدارة"
adminBtn.Visible = isAdmin
adminBtn.ZIndex = 20
adminBtn.Parent = gui

local adminBtnCorner = Instance.new("UICorner")
adminBtnCorner.CornerRadius = UDim.new(0, 9)
adminBtnCorner.Parent = adminBtn

-- 2) لوحة الإرسال
local panelFrame = Instance.new("Frame")
panelFrame.Name = "PanelFrame"
panelFrame.Size = UDim2.new(0, 560, 0, 330)
panelFrame.Position = UDim2.new(0.5, -280, 0.5, -165)
panelFrame.BackgroundColor3 = Color3.fromRGB(242, 243, 245)
panelFrame.BorderSizePixel = 0
panelFrame.Visible = false
panelFrame.ZIndex = 25
panelFrame.Parent = gui

local panelCorner = Instance.new("UICorner")
panelCorner.CornerRadius = UDim.new(0, 10)
panelCorner.Parent = panelFrame

local panelTopTitle = Instance.new("TextLabel")
panelTopTitle.Size = UDim2.new(1, -20, 0, 34)
panelTopTitle.Position = UDim2.new(0, 10, 0, 8)
panelTopTitle.BackgroundTransparency = 1
panelTopTitle.TextColor3 = Color3.fromRGB(45, 48, 54)
panelTopTitle.Font = Enum.Font.GothamBold
panelTopTitle.TextSize = 18
panelTopTitle.Text = "لإرسال الانذارات والتحذيرات - Guit"
panelTopTitle.ZIndex = 26
panelTopTitle.Parent = panelFrame

local typeLabel = Instance.new("TextLabel")
typeLabel.Size = UDim2.new(1, -20, 0, 22)
typeLabel.Position = UDim2.new(0, 10, 0, 42)
typeLabel.BackgroundTransparency = 1
typeLabel.TextColor3 = Color3.fromRGB(70, 74, 82)
typeLabel.Font = Enum.Font.GothamBold
typeLabel.TextSize = 14
typeLabel.Text = "نوع الانذار"
typeLabel.ZIndex = 26
typeLabel.Parent = panelFrame

local alertTypes = {
	{
		key = "NATURAL_DISASTER",
		label = "كوارث طبيعه",
		color = Color3.fromRGB(142, 76, 46),
		defaultSubject = "رساله طارئه",
		defaultSubType = "كوارث طبيعه",
		defaultBody = "تحذير من كارثة طبيعية (زلزال / تسونامي)! يرجى الابتعاد عن المناطق الخطرة والالتزام بتعليمات السلامة.",
		isMax = false,
		stopSiren = false,
	},
	{
		key = "SYSTEM_TEST",
		label = "اختبار النظام",
		color = Color3.fromRGB(36, 118, 178),
		defaultSubject = "تنبيه",
		defaultSubType = "اختبار النظام",
		defaultBody = "اختبار تجريبي لنظام الإنذارات والتحذيرات. لا يوجد خطر فعلي حاليًا.",
		isMax = false,
		stopSiren = false,
	},
	{
		key = "HOSTILE_THREAT",
		label = "تهديد معادي",
		color = Color3.fromRGB(166, 128, 32),
		defaultSubject = "رساله طارئه",
		defaultSubType = "تهديد معادي",
		defaultBody = "تتعرض منطقتك لتهديد معادي، عليك بالتزام الهدوء والتوجه إلى أقرب مكان آمن والابتعاد عن النوافذ والأبواب الزجاجية.",
		isMax = false,
		stopSiren = false,
	},
	{
		key = "MAX_LEVEL",
		label = "درجة قصوى",
		color = Color3.fromRGB(205, 52, 52),
		defaultSubject = "رساله طارئه",
		defaultSubType = "درجة قصوى",
		defaultBody = "إنذار درجة قصوى! تواجه منطقتك تهديدًا خطيرًا للغاية، التزم الهدوء وتوجه فورًا إلى مكان محصن واتبع تعليمات الدفاع المدني.",
		isMax = true,
		stopSiren = false,
	},
	{
		key = "ALL_CLEAR",
		label = "زوال الخطر",
		color = Color3.fromRGB(92, 168, 82),
		defaultSubject = "تنبيه",
		defaultSubType = "زوال الخطر",
		defaultBody = "زال الخطر ولله الحمد، يمكنك الآن التصرف بطريقة عادية وتم إيقاف صفارات الإنذار.",
		isMax = false,
		stopSiren = true,
	},
}

local selectedType = alertTypes[3]

local rowFrame = Instance.new("Frame")
rowFrame.Size = UDim2.new(1, -24, 0, 34)
rowFrame.Position = UDim2.new(0, 12, 0, 68)
rowFrame.BackgroundTransparency = 1
rowFrame.ZIndex = 26
rowFrame.Parent = panelFrame

local rowLayout = Instance.new("UIListLayout")
rowLayout.FillDirection = Enum.FillDirection.Horizontal
rowLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
rowLayout.Padding = UDim.new(0, 6)
rowLayout.Parent = rowFrame

local msgTitleLabel = Instance.new("TextLabel")
msgTitleLabel.Size = UDim2.new(1, -20, 0, 22)
msgTitleLabel.Position = UDim2.new(0, 10, 0, 108)
msgTitleLabel.BackgroundTransparency = 1
msgTitleLabel.TextColor3 = Color3.fromRGB(70, 74, 82)
msgTitleLabel.Font = Enum.Font.GothamBold
msgTitleLabel.TextSize = 14
msgTitleLabel.Text = "الرساله"
msgTitleLabel.ZIndex = 26
msgTitleLabel.Parent = panelFrame

local subjectBox = Instance.new("TextBox")
subjectBox.Name = "SubjectBox"
subjectBox.Size = UDim2.new(0, 340, 0, 34)
subjectBox.Position = UDim2.new(0.5, -170, 0, 132)
subjectBox.BackgroundColor3 = Color3.fromRGB(45, 48, 54)
subjectBox.TextColor3 = Color3.fromRGB(240, 242, 245)
subjectBox.Font = Enum.Font.GothamBold
subjectBox.TextSize = 15
subjectBox.Text = selectedType.defaultSubject
subjectBox.ClearTextOnFocus = false
subjectBox.ZIndex = 27
subjectBox.Parent = panelFrame

local subjCorner = Instance.new("UICorner")
subjCorner.CornerRadius = UDim.new(0, 6)
subjCorner.Parent = subjectBox

local bodyBox = Instance.new("TextBox")
bodyBox.Name = "BodyBox"
bodyBox.Size = UDim2.new(0, 470, 0, 86)
bodyBox.Position = UDim2.new(0.5, -235, 0, 174)
bodyBox.BackgroundColor3 = Color3.fromRGB(45, 48, 54)
bodyBox.TextColor3 = Color3.fromRGB(240, 242, 245)
bodyBox.Font = Enum.Font.GothamBold
bodyBox.TextSize = 15
bodyBox.TextWrapped = true
bodyBox.Text = selectedType.defaultBody
bodyBox.ClearTextOnFocus = false
bodyBox.ZIndex = 27
bodyBox.Parent = panelFrame

local bodyCorner = Instance.new("UICorner")
bodyCorner.CornerRadius = UDim.new(0, 8)
bodyCorner.Parent = bodyBox

local sendBtn = Instance.new("TextButton")
sendBtn.Name = "SendBtn"
sendBtn.Size = UDim2.new(0, 130, 0, 36)
sendBtn.Position = UDim2.new(0.5, -65, 1, -46)
sendBtn.BackgroundColor3 = Color3.fromRGB(165, 168, 174)
sendBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
sendBtn.Font = Enum.Font.GothamBold
sendBtn.TextSize = 16
sendBtn.Text = "إرسال"
sendBtn.ZIndex = 27
sendBtn.Parent = panelFrame

local sendCorner = Instance.new("UICorner")
sendCorner.CornerRadius = UDim.new(0, 8)
sendCorner.Parent = sendBtn

for _, item in ipairs(alertTypes) do
	local b = Instance.new("TextButton")
	b.Size = UDim2.new(0, 102, 1, 0)
	b.BackgroundColor3 = item.color
	b.TextColor3 = Color3.fromRGB(255, 255, 255)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 13
	b.Text = item.label
	b.ZIndex = 27
	b.Parent = rowFrame

	local bCorner = Instance.new("UICorner")
	bCorner.CornerRadius = UDim.new(0, 6)
	bCorner.Parent = b

	b.MouseButton1Click:Connect(function()
		if not isAdmin then return end
		selectedType = item
		subjectBox.Text = item.defaultSubject
		bodyBox.Text = item.defaultBody
		if item.stopSiren then
			stopAllSirens()
		end
	end)
end

-- 3) نافذة الإنذار المنبثقة + أيقونة ⚠️ تختفي وترجع بسرعة
local popupFrame = Instance.new("Frame")
popupFrame.Name = "PopupFrame"
popupFrame.Size = UDim2.new(0, 500, 0, 310)
popupFrame.Position = UDim2.new(0.5, -250, 0.5, -155)
popupFrame.BackgroundColor3 = Color3.fromRGB(246, 247, 249)
popupFrame.BorderSizePixel = 0
popupFrame.Visible = false
popupFrame.ZIndex = 40
popupFrame.Parent = gui

local popCorner = Instance.new("UICorner")
popCorner.CornerRadius = UDim.new(0, 14)
popCorner.Parent = popupFrame

local popStroke = Instance.new("UIStroke")
popStroke.Color = Color3.fromRGB(190, 195, 205)
popStroke.Thickness = 1.5
popStroke.Parent = popupFrame

local popTopTitle = Instance.new("TextLabel")
popTopTitle.Size = UDim2.new(1, -30, 0, 38)
popTopTitle.Position = UDim2.new(0, 15, 0, 12)
popTopTitle.BackgroundTransparency = 1
popTopTitle.TextColor3 = Color3.fromRGB(50, 53, 59)
popTopTitle.Font = Enum.Font.GothamBold
popTopTitle.TextSize = 22
popTopTitle.TextXAlignment = Enum.TextXAlignment.Right
popTopTitle.Text = "رساله طارئه"
popTopTitle.ZIndex = 41
popTopTitle.Parent = popupFrame

local popWarnIcon = Instance.new("TextLabel")
popWarnIcon.Name = "RedWarningBox"
popWarnIcon.Size = UDim2.new(0, 38, 0, 34)
popWarnIcon.Position = UDim2.new(1, -54, 0, 54)
popWarnIcon.BackgroundColor3 = Color3.fromRGB(220, 65, 58)
popWarnIcon.TextColor3 = Color3.fromRGB(255, 255, 255)
popWarnIcon.Font = Enum.Font.GothamBold
popWarnIcon.TextSize = 20
popWarnIcon.Text = "⚠️"
popWarnIcon.ZIndex = 42
popWarnIcon.Parent = popupFrame

local popIconCorner = Instance.new("UICorner")
popIconCorner.CornerRadius = UDim.new(0, 6)
popIconCorner.Parent = popWarnIcon

local popSubTitle = Instance.new("TextLabel")
popSubTitle.Size = UDim2.new(1, -84, 0, 32)
popSubTitle.Position = UDim2.new(0, 16, 0, 55)
popSubTitle.BackgroundTransparency = 1
popSubTitle.TextColor3 = Color3.fromRGB(105, 110, 120)
popSubTitle.Font = Enum.Font.GothamBold
popSubTitle.TextSize = 19
popSubTitle.TextXAlignment = Enum.TextXAlignment.Right
popSubTitle.Text = "تهديد معادي"
popSubTitle.ZIndex = 41
popSubTitle.Parent = popupFrame

local popBody = Instance.new("TextLabel")
popBody.Size = UDim2.new(1, -44, 0, 125)
popBody.Position = UDim2.new(0, 22, 0, 96)
popBody.BackgroundTransparency = 1
popBody.TextColor3 = Color3.fromRGB(95, 100, 110)
popBody.Font = Enum.Font.GothamBold
popBody.TextSize = 18
popBody.TextXAlignment = Enum.TextXAlignment.Right
popBody.TextYAlignment = Enum.TextYAlignment.Top
popBody.TextWrapped = true
popBody.Text = ""
popBody.ZIndex = 41
popBody.Parent = popupFrame

local okBtn = Instance.new("TextButton")
okBtn.Name = "OkBtn"
okBtn.Size = UDim2.new(0, 120, 0, 40)
okBtn.Position = UDim2.new(0.5, -60, 1, -52)
okBtn.BackgroundColor3 = Color3.fromRGB(232, 234, 238)
okBtn.TextColor3 = Color3.fromRGB(55, 60, 68)
okBtn.Font = Enum.Font.GothamBold
okBtn.TextSize = 18
okBtn.Text = "OK"
okBtn.ZIndex = 42
okBtn.Parent = popupFrame

local okCorner = Instance.new("UICorner")
okCorner.CornerRadius = UDim.new(0, 8)
okCorner.Parent = okBtn

local blinkThread = nil

local function stopFastBlink()
	if blinkThread then
		task.cancel(blinkThread)
		blinkThread = nil
	end
	popWarnIcon.Visible = false
end

local function startFastBlink()
	stopFastBlink()
	popWarnIcon.Visible = true
	blinkThread = task.spawn(function()
		while popupFrame.Visible do
			popWarnIcon.Visible = true
			task.wait(0.16)
			if not popupFrame.Visible then break end
			popWarnIcon.Visible = false
			task.wait(0.14)
		end
		popWarnIcon.Visible = false
	end)
end

-- 4) مربع الإدارة
local adminPanel = Instance.new("Frame")
adminPanel.Name = "AdminPanel"
adminPanel.Size = UDim2.new(0, 380, 0, 400)
adminPanel.Position = UDim2.new(0, 174, 0.20, 0)
adminPanel.BackgroundColor3 = Color3.fromRGB(22, 27, 36)
adminPanel.BorderSizePixel = 0
adminPanel.Visible = false
adminPanel.ZIndex = 28
adminPanel.Parent = gui

local adminCorner = Instance.new("UICorner")
adminCorner.CornerRadius = UDim.new(0, 12)
adminCorner.Parent = adminPanel

local adminStroke = Instance.new("UIStroke")
adminStroke.Color = Color3.fromRGB(85, 130, 215)
adminStroke.Thickness = 1.8
adminStroke.Parent = adminPanel

local adminTitle = Instance.new("TextLabel")
adminTitle.Size = UDim2.new(1, -16, 0, 32)
adminTitle.Position = UDim2.new(0, 8, 0, 6)
adminTitle.BackgroundTransparency = 1
adminTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
adminTitle.Font = Enum.Font.GothamBold
adminTitle.TextSize = 17
adminTitle.Text = "مربع الإدارة القوي"
adminTitle.ZIndex = 29
adminTitle.Parent = adminPanel

local targetBox = Instance.new("TextBox")
targetBox.Size = UDim2.new(1, -20, 0, 34)
targetBox.Position = UDim2.new(0, 10, 0, 42)
targetBox.BackgroundColor3 = Color3.fromRGB(38, 44, 56)
targetBox.TextColor3 = Color3.fromRGB(255, 255, 255)
targetBox.PlaceholderColor3 = Color3.fromRGB(165, 175, 190)
targetBox.Font = Enum.Font.GothamBold
targetBox.TextSize = 14
targetBox.PlaceholderText = "اسم اللاعب أو الآيدي للطرد"
targetBox.Text = ""
targetBox.ClearTextOnFocus = false
targetBox.ZIndex = 29
targetBox.Parent = adminPanel

local durationBox = Instance.new("TextBox")
durationBox.Size = UDim2.new(0.48, -12, 0, 34)
durationBox.Position = UDim2.new(0, 10, 0, 82)
durationBox.BackgroundColor3 = Color3.fromRGB(38, 44, 56)
durationBox.TextColor3 = Color3.fromRGB(255, 255, 255)
durationBox.PlaceholderColor3 = Color3.fromRGB(165, 175, 190)
durationBox.Font = Enum.Font.GothamBold
durationBox.TextSize = 14
durationBox.PlaceholderText = "مدة الطرد"
durationBox.Text = ""
durationBox.ClearTextOnFocus = false
durationBox.ZIndex = 29
durationBox.Parent = adminPanel

local unitBtn = Instance.new("TextButton")
unitBtn.Size = UDim2.new(0.52, -10, 0, 34)
unitBtn.Position = UDim2.new(0.48, 0, 0, 82)
unitBtn.BackgroundColor3 = Color3.fromRGB(50, 66, 94)
unitBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
unitBtn.Font = Enum.Font.GothamBold
unitBtn.TextSize = 14
unitBtn.Text = "الوقت: ثواني"
unitBtn.ZIndex = 29
unitBtn.Parent = adminPanel

local isMinutes = false
unitBtn.MouseButton1Click:Connect(function()
	isMinutes = not isMinutes
	unitBtn.Text = isMinutes and "الوقت: دقائق" or "الوقت: ثواني"
end)

local kickReasonBox = Instance.new("TextBox")
kickReasonBox.Size = UDim2.new(1, -20, 0, 34)
kickReasonBox.Position = UDim2.new(0, 10, 0, 122)
kickReasonBox.BackgroundColor3 = Color3.fromRGB(38, 44, 56)
kickReasonBox.TextColor3 = Color3.fromRGB(255, 255, 255)
kickReasonBox.PlaceholderColor3 = Color3.fromRGB(165, 175, 190)
kickReasonBox.Font = Enum.Font.GothamBold
kickReasonBox.TextSize = 14
kickReasonBox.PlaceholderText = "سبب الطرد (اختياري)"
kickReasonBox.Text = ""
kickReasonBox.ClearTextOnFocus = false
kickReasonBox.ZIndex = 29
kickReasonBox.Parent = adminPanel

local kickBtn = Instance.new("TextButton")
kickBtn.Size = UDim2.new(1, -20, 0, 36)
kickBtn.Position = UDim2.new(0, 10, 0, 162)
kickBtn.BackgroundColor3 = Color3.fromRGB(205, 35, 42)
kickBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
kickBtn.Font = Enum.Font.GothamBold
kickBtn.TextSize = 15
kickBtn.Text = "تنفيذ الطرد الفوري"
kickBtn.ZIndex = 29
kickBtn.Parent = adminPanel

local adminMsgBox = Instance.new("TextBox")
adminMsgBox.Size = UDim2.new(1, -20, 0, 52)
adminMsgBox.Position = UDim2.new(0, 10, 0, 206)
adminMsgBox.BackgroundColor3 = Color3.fromRGB(38, 44, 56)
adminMsgBox.TextColor3 = Color3.fromRGB(255, 255, 255)
adminMsgBox.PlaceholderColor3 = Color3.fromRGB(165, 175, 190)
adminMsgBox.Font = Enum.Font.GothamBold
adminMsgBox.TextSize = 14
adminMsgBox.PlaceholderText = "اكتب رسالة من الإدارة..."
adminMsgBox.Text = ""
adminMsgBox.TextWrapped = true
adminMsgBox.ClearTextOnFocus = false
adminMsgBox.ZIndex = 29
adminMsgBox.Parent = adminPanel

local msgDurBox = Instance.new("TextBox")
msgDurBox.Size = UDim2.new(0.42, -12, 0, 36)
msgDurBox.Position = UDim2.new(0, 10, 0, 264)
msgDurBox.BackgroundColor3 = Color3.fromRGB(38, 44, 56)
msgDurBox.TextColor3 = Color3.fromRGB(255, 255, 255)
msgDurBox.PlaceholderColor3 = Color3.fromRGB(165, 175, 190)
msgDurBox.Font = Enum.Font.GothamBold
msgDurBox.TextSize = 14
msgDurBox.PlaceholderText = "مدة الرسالة (ث)"
msgDurBox.Text = "8"
msgDurBox.ClearTextOnFocus = false
msgDurBox.ZIndex = 29
msgDurBox.Parent = adminPanel

local sendAdminMsgBtn = Instance.new("TextButton")
sendAdminMsgBtn.Size = UDim2.new(0.58, -10, 0, 36)
sendAdminMsgBtn.Position = UDim2.new(0.42, 0, 0, 264)
sendAdminMsgBtn.BackgroundColor3 = Color3.fromRGB(38, 115, 195)
sendAdminMsgBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
sendAdminMsgBtn.Font = Enum.Font.GothamBold
sendAdminMsgBtn.TextSize = 14
sendAdminMsgBtn.Text = "إرسال رسالة الإدارة"
sendAdminMsgBtn.ZIndex = 29
sendAdminMsgBtn.Parent = adminPanel

local sirenMaxBtn = Instance.new("TextButton")
sirenMaxBtn.Size = UDim2.new(0.5, -14, 0, 34)
sirenMaxBtn.Position = UDim2.new(0, 10, 0, 306)
sirenMaxBtn.BackgroundColor3 = Color3.fromRGB(175, 38, 38)
sirenMaxBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
sirenMaxBtn.Font = Enum.Font.GothamBold
sirenMaxBtn.TextSize = 13
sirenMaxBtn.Text = "تشغيل صفارات قصوى"
sirenMaxBtn.ZIndex = 29
sirenMaxBtn.Parent = adminPanel

local sirenStopBtn = Instance.new("TextButton")
sirenStopBtn.Size = UDim2.new(0.5, -14, 0, 34)
sirenStopBtn.Position = UDim2.new(0.5, 4, 0, 306)
sirenStopBtn.BackgroundColor3 = Color3.fromRGB(62, 145, 68)
sirenStopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
sirenStopBtn.Font = Enum.Font.GothamBold
sirenStopBtn.TextSize = 13
sirenStopBtn.Text = "إيقاف الصفارات"
sirenStopBtn.ZIndex = 29
sirenStopBtn.Parent = adminPanel

local adminStatus = Instance.new("TextLabel")
adminStatus.Size = UDim2.new(1, -20, 0, 26)
adminStatus.Position = UDim2.new(0, 10, 1, -30)
adminStatus.BackgroundTransparency = 1
adminStatus.TextColor3 = Color3.fromRGB(210, 220, 235)
adminStatus.Font = Enum.Font.GothamBold
adminStatus.TextSize = 13
adminStatus.Text = "جاهز"
adminStatus.ZIndex = 29
adminStatus.Parent = adminPanel

-- شريط علوي لرسائل الإدارة
local adminBanner = Instance.new("Frame")
adminBanner.Name = "AdminBanner"
adminBanner.Size = UDim2.new(0, 500, 0, 52)
adminBanner.Position = UDim2.new(0.5, -250, 0, 14)
adminBanner.BackgroundColor3 = Color3.fromRGB(28, 30, 36)
adminBanner.BorderSizePixel = 0
adminBanner.Visible = false
adminBanner.ZIndex = 50
adminBanner.Parent = gui

local bannerCorner = Instance.new("UICorner")
bannerCorner.CornerRadius = UDim.new(0, 10)
bannerCorner.Parent = adminBanner

local bannerText = Instance.new("TextLabel")
bannerText.Size = UDim2.new(1, -16, 1, 0)
bannerText.Position = UDim2.new(0, 8, 0, 0)
bannerText.BackgroundTransparency = 1
bannerText.TextColor3 = Color3.fromRGB(255, 255, 255)
bannerText.Font = Enum.Font.GothamBold
bannerText.TextSize = 17
bannerText.TextWrapped = true
bannerText.Text = ""
bannerText.ZIndex = 51
bannerText.Parent = adminBanner

local bannerToken = 0

local function showAdminBanner(msg, sec)
	bannerToken += 1
	local cur = bannerToken
	bannerText.Text = "⛔رسالة من الادارة (" .. tostring(msg) .. ")⛔"
	adminBanner.Visible = true
	task.delay((sec and sec > 0) and sec or 8, function()
		if cur == bannerToken then
			adminBanner.Visible = false
		end
	end)
end

local function triggerAlert(item, subj, body)
	popTopTitle.Text = subj ~= "" and subj or (item and item.defaultSubject or "رساله طارئه")
	popSubTitle.Text = item and item.defaultSubType or "تهديد معادي"
	popBody.Text = body ~= "" and body or (item and item.defaultBody or "")
	popupFrame.Visible = true

	if item and item.stopSiren then
		stopFastBlink()
		stopAllSirens()
	else
		startFastBlink()
		startSiren(item and item.isMax == true)
	end
end

toggleBtn.MouseButton1Click:Connect(function()
	if not isAdmin then return end
	adminPanel.Visible = false
	panelFrame.Visible = not panelFrame.Visible
end)

adminBtn.MouseButton1Click:Connect(function()
	if not isAdmin then return end
	panelFrame.Visible = false
	adminPanel.Visible = not adminPanel.Visible
end)

sendBtn.MouseButton1Click:Connect(function()
	if not isAdmin then return end
	panelFrame.Visible = false
	triggerAlert(selectedType, subjectBox.Text, bodyBox.Text)
	if alertEvent then
		pcall(function()
			alertEvent:FireServer({
				type = "ALERT_MSG",
				key = selectedType.key,
				subject = subjectBox.Text,
				body = bodyBox.Text,
			})
		end)
	end
end)

okBtn.MouseButton1Click:Connect(function()
	stopFastBlink()
	popupFrame.Visible = false
end)

kickBtn.MouseButton1Click:Connect(function()
	if not isAdmin then return end
	local q = string.lower(string.match(targetBox.Text or "", "^%s*(.-)%s*$") or "")
	local targetPlr = nil
	for _, p in ipairs(Players:GetPlayers()) do
		if tostring(p.UserId) == q or string.lower(p.Name) == q or string.lower(p.DisplayName) == q then
			targetPlr = p
			break
		end
	end
	if not targetPlr then
		adminStatus.Text = "اللاعب غير موجود داخل الماب"
		return
	end
	local raw = tonumber(durationBox.Text) or 0
	local sec = isMinutes and (raw * 60) or raw
	local extraReason = string.match(kickReasonBox.Text or "", "^%s*(.-)%s*$") or ""
	local reason = "تم طردك بواسطة الإدارة"
	if raw > 0 then
		reason ..= " - المدة: " .. tostring(raw) .. (isMinutes and " دقيقة" or " ثانية")
	end
	if extraReason ~= "" then
		reason ..= " | السبب: " .. extraReason
	end
	if kickEvent then
		pcall(function() kickEvent:FireServer(targetPlr.UserId, sec, reason) end)
	end
	pcall(function() targetPlr:Kick(reason) end)
	adminStatus.Text = "تم طرد: " .. targetPlr.Name
end)

sendAdminMsgBtn.MouseButton1Click:Connect(function()
	if not isAdmin then return end
	local msg = string.match(adminMsgBox.Text or "", "^%s*(.-)%s*$") or ""
	if msg == "" then
		adminStatus.Text = "اكتب رسالة أولاً"
		return
	end
	local sec = tonumber(msgDurBox.Text) or 8
	adminPanel.Visible = false
	showAdminBanner(msg, sec)
	if alertEvent then
		pcall(function()
			alertEvent:FireServer({ type = "ADMIN_MSG", message = msg, duration = sec })
		end)
	end
end)

sirenMaxBtn.MouseButton1Click:Connect(function()
	if not isAdmin then return end
	startSiren(true)
	adminStatus.Text = "تم تشغيل صفارات الإنذار القصوى"
end)

sirenStopBtn.MouseButton1Click:Connect(function()
	if not isAdmin then return end
	stopFastBlink()
	stopAllSirens()
	adminStatus.Text = "تم إيقاف صفارات الإنذار"
end)

if alertEvent then
	alertEvent.OnClientEvent:Connect(function(payload)
		if type(payload) == "table" then
			if payload.type == "ADMIN_MSG" then
				showAdminBanner(payload.message, payload.duration)
			elseif payload.type == "ALERT_MSG" then
				local found = alertTypes[3]
				for _, it in ipairs(alertTypes) do
					if it.key == payload.key then
						found = it
						break
					end
				end
				triggerAlert(found, payload.subject, payload.body)
			end
		end
	end)
end
