local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local SoundService = game:GetService("SoundService")

local player = Players.LocalPlayer
local gui = script.Parent
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true

-- ===== الصلاحية (حط الآيدي حقك هنا) =====
local ALLOWED_USER_IDS = {
	[1878201509] = true,
}

local isAdmin = ALLOWED_USER_IDS[player.UserId] == true
print("[ALERT] UserId:", player.UserId, "| isAdmin:", isAdmin)

-- ===== الريموتات =====
local alertEvent = ReplicatedStorage:FindFirstChild("AlertEvent")
if not alertEvent and isAdmin then
	alertEvent = Instance.new("RemoteEvent")
	alertEvent.Name = "AlertEvent"
	alertEvent.Parent = ReplicatedStorage
end

local kickEvent = ReplicatedStorage:FindFirstChild("AdminKickEvent")
if not kickEvent and isAdmin then
	kickEvent = Instance.new("RemoteEvent")
	kickEvent.Name = "AdminKickEvent"
	kickEvent.Parent = ReplicatedStorage
end

-- ===== تنظيف الـ GUI =====
for _, child in ipairs(gui:GetChildren()) do
	if child ~= script then
		child:Destroy()
	end
end

-- ===== الصفارات =====
local SIREN_ID = "rbxassetid://9114221580"

local sirenSound = SoundService:FindFirstChild("EmergencySirenLoop") or Instance.new("Sound")
sirenSound.Name = "EmergencySirenLoop"
sirenSound.SoundId = SIREN_ID
sirenSound.Looped = true
sirenSound.Volume = 0
sirenSound.PlaybackSpeed = 1
sirenSound.Parent = SoundService

local sirenMaxSound = SoundService:FindFirstChild("EmergencySirenMaxLoop") or Instance.new("Sound")
sirenMaxSound.Name = "EmergencySirenMaxLoop"
sirenMaxSound.SoundId = SIREN_ID
sirenMaxSound.Looped = true
sirenMaxSound.Volume = 0
sirenMaxSound.PlaybackSpeed = 1.12
sirenMaxSound.Parent = SoundService

local function stopAllSirens()
	sirenSound.Volume = 0
	sirenMaxSound.Volume = 0
	sirenSound:Stop()
	sirenMaxSound:Stop()
end

local function startSiren(isMax)
	if isMax then
		sirenSound.Volume = 3.0
		sirenMaxSound.Volume = 3.0
		if not sirenSound.IsPlaying then sirenSound:Play() end
		if not sirenMaxSound.IsPlaying then sirenMaxSound:Play() end
	else
		sirenMaxSound.Volume = 0
		sirenMaxSound:Stop()
		sirenSound.Volume = 1.4
		if not sirenSound.IsPlaying then sirenSound:Play() end
	end
end

-- ===== زر الإنذار =====
local toggleBtn = Instance.new("ImageButton")
toggleBtn.Name = "ToggleBtn"
toggleBtn.Size = UDim2.new(0, 148, 0, 58)
toggleBtn.Position = UDim2.new(0, 14, 0.34, 0)
toggleBtn.BackgroundColor3 = Color3.fromRGB(35, 38, 45)
toggleBtn.Image = "rbxassetid://73929008969565"
toggleBtn.ScaleType = Enum.ScaleType.Fit
toggleBtn.Visible = true -- ✅ تظهر للجميع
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

-- ===== زر مربع الإدارة =====
local adminBtn = Instance.new("TextButton")
adminBtn.Name = "AdminToggleBtn"
adminBtn.Size = UDim2.new(0, 148, 0, 44)
adminBtn.Position = UDim2.new(0, 14, 0.34, 66)
adminBtn.BackgroundColor3 = Color3.fromRGB(36, 48, 70)
adminBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
adminBtn.Font = Enum.Font.GothamBold
adminBtn.TextSize = 15
adminBtn.Text = "مربع الإدارة"
adminBtn.Visible = true -- ✅ تظهر للجميع
adminBtn.ZIndex = 20
adminBtn.Parent = gui

local adminBtnCorner = Instance.new("UICorner")
adminBtnCorner.CornerRadius = UDim.new(0, 9)
adminBtnCorner.Parent = adminBtn

-- ===== لوحة الإرسال =====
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
	{ key="NATURAL_DISASTER", label="كوارث طبيعه", color=Color3.fromRGB(142,76,46),
	  defaultSubject="رساله طارئه",
	  defaultBody="تحذير من كارثة طبيعية (تسونامي / زلزال)! يرجى الابتعاد عن المناطق الخطرة والالتزام بتعليمات السلامة.",
	  isMax=false, stopSiren=false },
	{ key="SYSTEM_TEST", label="اختبار النظام", color=Color3.fromRGB(36,118,178),
	  defaultSubject="تنبيه",
	  defaultBody="اختبار تجريبي لنظام الإنذارات والتحذيرات. لا يوجد خطر فعلي حاليًا.",
	  isMax=false, stopSiren=false },
	{ key="HOSTILE_THREAT", label="تهديد معادي", color=Color3.fromRGB(166,128,32),
	  defaultSubject="رساله طارئه",
	  defaultBody="تتعرض منطقتك لتهديد معادي، عليك بالتزام الهدوء والتوجه إلى أقرب مكان آمن والابتعاد عن النوافذ والأبواب الزجاجية.",
	  isMax=false, stopSiren=false },
	{ key="MAX_LEVEL", label="درجة قصوى", color=Color3.fromRGB(205,52,52),
	  defaultSubject="تحذير طارئ",
	  defaultBody="إنذار درجة قصوى! تواجه منطقتك تهديدًا خطيرًا للغاية، التزم الهدوء وتوجه فورًا إلى مكان محصن واتبع تعليمات الدفاع المدني.",
	  isMax=true, stopSiren=false },
	{ key="ALL_CLEAR", label="زوال الخطر", color=Color3.fromRGB(92,168,82),
	  defaultSubject="تنبيه",
	  defaultBody="زال الخطر ولله الحمد، يمكنك الآن التصرف بطريقة عادية وتم إيقاف صفارات الإنذار.",
	  isMax=false, stopSiren=true },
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
		selectedType = item
		subjectBox.Text = item.defaultSubject
		bodyBox.Text = item.defaultBody
		if item.stopSiren then stopAllSirens() end
	end)
end

-- ===== نافذة الإنذار =====
local popupFrame = Instance.new("Frame")
popupFrame.Name = "PopupFrame"
popupFrame.Size = UDim2.new(0, 420, 0, 250)
popupFrame.Position = UDim2.new(0.5, -210, 0.5, -125)
popupFrame.BackgroundColor3 = Color3.fromRGB(246, 247, 249)
popupFrame.BorderSizePixel = 0
popupFrame.Visible = false
popupFrame.ZIndex = 40
popupFrame.Parent = gui

local popCorner = Instance.new("UICorner")
popCorner.CornerRadius = UDim.new(0, 12)
popCorner.Parent = popupFrame

local popStroke = Instance.new("UIStroke")
popStroke.Color = Color3.fromRGB(190, 195, 205)
popStroke.Thickness = 1.5
popStroke.Parent = popupFrame

local popTopTitle = Instance.new("TextLabel")
popTopTitle.Size = UDim2.new(1, -24, 0, 32)
popTopTitle.Position = UDim2.new(0, 12, 0, 8)
popTopTitle.BackgroundTransparency = 1
popTopTitle.TextColor3 = Color3.fromRGB(45, 48, 54)
popTopTitle.Font = Enum.Font.GothamBold
popTopTitle.TextSize = 18
popTopTitle.Text = "رساله طارئه"
popTopTitle.ZIndex = 41
popTopTitle.Parent = popupFrame

local popWarnIcon = Instance.new("TextLabel")
popWarnIcon.Size = UDim2.new(0, 26, 0, 24)
popWarnIcon.Position = UDim2.new(1, -38, 0, 44)
popWarnIcon.BackgroundColor3 = Color3.fromRGB(218, 68, 60)
popWarnIcon.TextColor3 = Color3.fromRGB(255, 255, 255)
popWarnIcon.Font = Enum.Font.GothamBold
popWarnIcon.TextSize = 15
popWarnIcon.Text = "!"
popWarnIcon.ZIndex = 42
popWarnIcon.Parent = popupFrame

local popIconCorner = Instance.new("UICorner")
popIconCorner.CornerRadius = UDim.new(0, 5)
popIconCorner.Parent = popWarnIcon

local popSubTitle = Instance.new("TextLabel")
popSubTitle.Size = UDim2.new(1, -76, 0, 26)
popSubTitle.Position = UDim2.new(0, 12, 0, 43)
popSubTitle.BackgroundTransparency = 1
popSubTitle.TextColor3 = Color3.fromRGB(95, 100, 110)
popSubTitle.Font = Enum.Font.GothamBold
popSubTitle.TextSize = 16
popSubTitle.Text = "تحذير"
popSubTitle.ZIndex = 41
popSubTitle.Parent = popupFrame

local popBody = Instance.new("TextLabel")
popBody.Size = UDim2.new(1, -32, 0, 105)
popBody.Position = UDim2.new(0, 16, 0, 74)
popBody.BackgroundTransparency = 1
popBody.TextColor3 = Color3.fromRGB(85, 90, 100)
popBody.Font = Enum.Font.GothamBold
popBody.TextSize = 15
popBody.TextWrapped = true
popBody.Text = ""
popBody.ZIndex = 41
popBody.Parent = popupFrame

local okBtn = Instance.new("TextButton")
okBtn.Name = "OkBtn"
okBtn.Size = UDim2.new(0, 110, 0, 36)
okBtn.Position = UDim2.new(0.5, -55, 1, -46)
okBtn.BackgroundColor3 = Color3.fromRGB(232, 234, 238)
okBtn.TextColor3 = Color3.fromRGB(55, 60, 68)
okBtn.Font = Enum.Font.GothamBold
okBtn.TextSize = 16
okBtn.Text = "OK"
okBtn.ZIndex = 42
okBtn.Parent = popupFrame

local okCorner = Instance.new("UICorner")
okCorner.CornerRadius = UDim.new(0, 8)
okCorner.Parent = okBtn

-- ===== مربع الإدارة =====
local adminPanel = Instance.new("Frame")
adminPanel.Name = "AdminPanel"
adminPanel.Size = UDim2.new(0, 350, 0, 350)
adminPanel.Position = UDim2.new(0, 174, 0.24, 0)
adminPanel.BackgroundColor3 = Color3.fromRGB(24, 28, 36)
adminPanel.BorderSizePixel = 0
adminPanel.Visible = false
adminPanel.ZIndex = 28
adminPanel.Parent = gui

local adminCorner = Instance.new("UICorner")
adminCorner.CornerRadius = UDim.new(0, 12)
adminCorner.Parent = adminPanel

local adminTitle = Instance.new("TextLabel")
adminTitle.Size = UDim2.new(1, -16, 0, 32)
adminTitle.Position = UDim2.new(0, 8, 0, 6)
adminTitle.BackgroundTransparency = 1
adminTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
adminTitle.Font = Enum.Font.GothamBold
adminTitle.TextSize = 16
adminTitle.Text = "مربع الإدارة"
adminTitle.ZIndex = 29
adminTitle.Parent = adminPanel

local targetBox = Instance.new("TextBox")
targetBox.Size = UDim2.new(1, -20, 0, 36)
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
durationBox.Size = UDim2.new(0.54, -14, 0, 36)
durationBox.Position = UDim2.new(0, 10, 0, 84)
durationBox.BackgroundColor3 = Color3.fromRGB(38, 44, 56)
durationBox.TextColor3 = Color3.fromRGB(255, 255, 255)
durationBox.PlaceholderColor3 = Color3.fromRGB(165, 175, 190)
durationBox.Font = Enum.Font.GothamBold
durationBox.TextSize = 14
durationBox.PlaceholderText = "المدة (رقم)"
durationBox.Text = ""
durationBox.ClearTextOnFocus = false
durationBox.ZIndex = 29
durationBox.Parent = adminPanel

local unitBtn = Instance.new("TextButton")
unitBtn.Size = UDim2.new(0.46, -10, 0, 36)
unitBtn.Position = UDim2.new(0.54, 0, 0, 84)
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

local kickBtn = Instance.new("TextButton")
kickBtn.Size = UDim2.new(1, -20, 0, 36)
kickBtn.Position = UDim2.new(0, 10, 0, 126)
kickBtn.BackgroundColor3 = Color3.fromRGB(190, 35, 40)
kickBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
kickBtn.Font = Enum.Font.GothamBold
kickBtn.TextSize = 15
kickBtn.Text = "طرد اللاعب"
kickBtn.ZIndex = 29
kickBtn.Parent = adminPanel

local adminMsgBox = Instance.new("TextBox")
adminMsgBox.Size = UDim2.new(1, -20, 0, 58)
adminMsgBox.Position = UDim2.new(0, 10, 0, 170)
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
msgDurBox.Size = UDim2.new(0.45, -14, 0, 36)
msgDurBox.Position = UDim2.new(0, 10, 0, 234)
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
sendAdminMsgBtn.Size = UDim2.new(0.55, -10, 0, 36)
sendAdminMsgBtn.Position = UDim2.new(0.45, 0, 0, 234)
sendAdminMsgBtn.BackgroundColor3 = Color3.fromRGB(38, 115, 195)
sendAdminMsgBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
sendAdminMsgBtn.Font = Enum.Font.GothamBold
sendAdminMsgBtn.TextSize = 14
sendAdminMsgBtn.Text = "إرسال رسالة الإدارة"
sendAdminMsgBtn.ZIndex = 29
sendAdminMsgBtn.Parent = adminPanel

local adminStatus = Instance.new("TextLabel")
adminStatus.Size = UDim2.new(1, -20, 0, 28)
adminStatus.Position = UDim2.new(0, 10, 1, -34)
adminStatus.BackgroundTransparency = 1
adminStatus.TextColor3 = Color3.fromRGB(210, 220, 235)
adminStatus.Font = Enum.Font.GothamBold
adminStatus.TextSize = 13
adminStatus.Text = "جاهز"
adminStatus.ZIndex = 29
adminStatus.Parent = adminPanel

-- ===== بانر الإدارة =====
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
	popSubTitle.Text = item and item.label or "تحذير"
	popBody.Text = body ~= "" and body or (item and item.defaultBody or "")
	popupFrame.Visible = true

	if item and item.stopSiren then
		stopAllSirens()
	else
		startSiren(item and item.isMax == true)
	end
end

-- ===== أحداث الأزرار =====
toggleBtn.MouseButton1Click:Connect(function()
	adminPanel.Visible = false
	panelFrame.Visible = not panelFrame.Visible
end)

adminBtn.MouseButton1Click:Connect(function()
	panelFrame.Visible = false
	adminPanel.Visible = not adminPanel.Visible
end)

sendBtn.MouseButton1Click:Connect(function()
	if not isAdmin then
		adminStatus.Text = "أنت لست أدمن"
		return
	end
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
	popupFrame.Visible = false
end)

kickBtn.MouseButton1Click:Connect(function()
	if not isAdmin then
		adminStatus.Text = "أنت لست أدمن"
		return
	end
	local q = string.lower(string.match(targetBox.Text or "", "^%s*(.-)%s*$") or "")
	if q == "" then
		adminStatus.Text = "أدخل اسم اللاعب أو الآيدي"
		return
	end

	local targetPlr = nil
	for _, p in ipairs(Players:GetPlayers()) do
		local uIdMatch = tostring(p.UserId) == q
		local nameMatch = string.lower(p.Name) == q or string.lower(p.DisplayName) == q
		if uIdMatch or nameMatch then
			targetPlr = p
			break
		end
	end

	if not targetPlr then
		adminStatus.Text = "لم يتم العثور على اللاعب"
		return
	end

	local dur = tonumber(durationBox.Text) or 0
	if isMinutes then dur = dur * 60 end

	adminStatus.Text = "تم طرد: " .. targetPlr.Name
	if kickEvent then
		pcall(function()
			kickEvent:FireServer({
				targetUserId = targetPlr.UserId,
				duration = dur,
			})
		end)
	end
end)

sendAdminMsgBtn.MouseButton1Click:Connect(function()
	if not isAdmin then
		adminStatus.Text = "أنت لست أدمن"
		return
	end
	local msg = adminMsgBox.Text
	if msg == "" then
		adminStatus.Text = "اكتب الرسالة أولاً"
		return
	end
	local dur = tonumber(msgDurBox.Text) or 8
	showAdminBanner(msg, dur)
	adminStatus.Text = "تم إرسال الرسالة"
	if alertEvent then
		pcall(function()
			alertEvent:FireServer({
				type = "ADMIN_MESSAGE",
				message = msg,
				duration = dur,
			})
		end)
	end
end)

-- ===== استقبال من السيرفر =====
if alertEvent then
	alertEvent.OnClientEvent:Connect(function(data)
		if typeof(data) ~= "table" then return end
		if data.type == "ALERT_MSG" then
			local item = nil
			for _, t in ipairs(alertTypes) do
				if t.key == data.key then item = t break end
			end
			triggerAlert(item, data.subject or "", data.body or "")
		elseif data.type == "ADMIN_MESSAGE" then
			showAdminBanner(data.message or "", tonumber(data.duration) or 8)
		end
	end)
end
