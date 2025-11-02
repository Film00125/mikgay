local Plr = game.Players.LocalPlayer.Name


pcall(function()
    local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

    local Window = Rayfield:CreateWindow({
        Name = "Rayfield Example Window",
        Icon = 0,
        LoadingTitle = "พี่ฟิล์มเอง",
        LoadingSubtitle = "by ฟิล์ม",
        ShowText = "Rayfield",
        Theme = "Default",
        ToggleUIKeybind = "K",
        DisableRayfieldPrompts = false,
        DisableBuildWarnings = false,
        ConfigurationSaving = {Enabled = true, FolderName = nil, FileName = "Big Hub"},
        Discord = {Enabled = false, Invite = "noinvitelink", RememberJoins = true},
        KeySystem = false
    })

local Tab = Window:CreateTab("Main", 4483362458)
local Section = Tab:CreateSection("Highlight Controller")

-- เพิ่ม Toggle ใน UI
local Toggle = Tab:CreateToggle({
	Name = "🟥 Highlight ทั้งแมพ",
	CurrentValue = false,
	Flag = "HighlightToggle",
	Callback = function(Value)
	
	_G.ESP = Value

while _G.ESP do wait(.1)
    for i,v in pairs(game.Players:GetPlayers()) do
    local Char = v.Character:FindFirstChild("ESP")
    if not Char and v.Name ~= Plr and _G.ESP then
        local hl = Instance.new("Highlight")
        hl.Name = "ESP"
        hl.Parent = v.Character
    elseif not _G.ESP and Char then
        Char:Destroy()
        end
    end
end

--[[
Local hl = Instance.new("Highlight")
hl.Name = "ESP"
Parent = nil
]]
	
	end,
})

-- โหลดเสร็จเปิด UI
Rayfield:Notify({
	Title = "Highlight UI Loaded",
	Content = "กดเปิด Toggle เพื่อเปิด/ปิด Highlight สีแดงจาง ๆ ทั้งแมพ",
	Duration = 5
})

--------------------------------------------------------
-- 🕊️ Fly Section
--------------------------------------------------------

local FlySection = Tab:CreateSection("🕊️ Fly Controller")

local flying = false
local flySpeed = 50
local bodyGyro, bodyVel
local Player = game.Players.LocalPlayer
local UserInputService = game:GetService("UserInputService")

-- ฟังก์ชันเปิด/ปิดการบิน
local function setFlying(state)
	local character = Player.Character
	if not character or not character:FindFirstChild("HumanoidRootPart") then return end
	local root = character.HumanoidRootPart

	if state then
		if bodyGyro then bodyGyro:Destroy() end
		if bodyVel then bodyVel:Destroy() end

		bodyGyro = Instance.new("BodyGyro")
		bodyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
		bodyGyro.P = 10000
		bodyGyro.CFrame = root.CFrame
		bodyGyro.Parent = root

		bodyVel = Instance.new("BodyVelocity")
		bodyVel.MaxForce = Vector3.new(9e9, 9e9, 9e9)
		bodyVel.Velocity = Vector3.zero
		bodyVel.Parent = root

		flying = true

		-- อัปเดตทิศทางการบิน
		task.spawn(function()
			while flying and root.Parent do
				task.wait()
				bodyGyro.CFrame = workspace.CurrentCamera.CFrame
				local moveDir = Vector3.zero
				if UserInputService:IsKeyDown(Enum.KeyCode.W) then
					moveDir = moveDir + workspace.CurrentCamera.CFrame.LookVector
				end
				if UserInputService:IsKeyDown(Enum.KeyCode.S) then
					moveDir = moveDir - workspace.CurrentCamera.CFrame.LookVector
				end
				if UserInputService:IsKeyDown(Enum.KeyCode.A) then
					moveDir = moveDir - workspace.CurrentCamera.CFrame.RightVector
				end
				if UserInputService:IsKeyDown(Enum.KeyCode.D) then
					moveDir = moveDir + workspace.CurrentCamera.CFrame.RightVector
				end
				bodyVel.Velocity = moveDir * flySpeed
			end
		end)
	else
		flying = false
		if bodyGyro then bodyGyro:Destroy() end
		if bodyVel then bodyVel:Destroy() end
	end
end

-- Toggle สำหรับบิน
local ToggleFly = Tab:CreateToggle({
	Name = "🕊️ เปิด/ปิดโหมดบิน",
	CurrentValue = false,
	Flag = "FlyToggle",
	Callback = function(Value)
		setFlying(Value)
	end,
})

-- Slider ปรับความเร็วบิน
local SpeedSlider = Tab:CreateSlider({
	Name = "⚡ ความเร็วบิน",
	Range = {10, 300},
	Increment = 10,
	CurrentValue = 50,
	Flag = "FlySpeed",
	Callback = function(Value)
		flySpeed = Value
	end,
})

--------------------------------------------------------
-- แจ้งเตือนโหลดเสร็จ
--------------------------------------------------------
Rayfield:Notify({
	Title = "🚀 Loaded!",
	Content = "UI พร้อมใช้งานแล้ว — Toggle Highlight และบินได้เลย!",
	Duration = 5
})

--------------------------------------------------------
-- 🧱 Wall Hop Section
--------------------------------------------------------
local WallHopSection = Tab:CreateSection("🧱 Wall Hop Controller")

local wallHopEnabled = false
local wallHopForce = 60 -- ความแรงในการดีดจากกำแพง
local wallHopCooldown = false

local function tryWallHop()
	pcall(function()
		if not wallHopEnabled or wallHopCooldown then return end

		local char = Player.Character
		local root = char and char:FindFirstChild("HumanoidRootPart")
		local humanoid = char and char:FindFirstChildOfClass("Humanoid")
		if not (char and root and humanoid) then return end

		-- ตรวจหากำแพงด้านหน้า
		local ray = Ray.new(root.Position, root.CFrame.LookVector * 3)
		local hit, pos = workspace:FindPartOnRay(ray, char)
		if hit and humanoid:GetState() == Enum.HumanoidStateType.Freefall then
			wallHopCooldown = true
			humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
			root.Velocity = Vector3.new(root.Velocity.X, wallHopForce, root.Velocity.Z)
			task.wait(0.3)
			wallHopCooldown = false
		end
	end)
end

UserInputService.InputBegan:Connect(function(input, processed)
	pcall(function()
		if input.KeyCode == Enum.KeyCode.Space and wallHopEnabled then
			tryWallHop()
		end
	end)
end)

Tab:CreateToggle({
	Name = "🧱 เปิด/ปิด Wall Hop",
	CurrentValue = false,
	Flag = "WallHopToggle",
	Callback = function(Value)
		pcall(function()
			wallHopEnabled = Value
		end)
	end,
})

Tab:CreateSlider({
	Name = "💨 แรงดีดกำแพง",
	Range = {30, 150},
	Increment = 5,
	CurrentValue = 60,
	Flag = "WallHopPower",
	Callback = function(Value)
		pcall(function()
			wallHopForce = Value
		end)
	end,
})

--------------------------------------------------------
                -- Notify Loaded
--------------------------------------------------------
pcall(function()
	Rayfield:Notify({
		Title = "✅ Loaded!",
		Content = "Highlight + Fly + WallHop พร้อมใช้งาน!",
		Duration = 5
	})

end)

    -- ========================== Auto Farm Tab ==========================
    local Tab = Window:CreateTab("auto farm", 4483362458)
    local Section = Tab:CreateSection("farm")

    local Toggle = Tab:CreateToggle({
        Name = "auto farm",
        CurrentValue = false,
        Flag = "ToggleAutoFarm",
        Callback = function(Value)
            _G.autofarmloop = Value
            while _G.autofarmloop do wait(0.000001)
                game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.5.1"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("TrainService"):WaitForChild("RE"):WaitForChild("Train"):FireServer()
            end
        end
    })

    local Toggle = Tab:CreateToggle({
        Name = "auto rebirth",
        CurrentValue = false,
        Flag = "ToggleAutoRebirth",
        Callback = function(Value)
            _G.autorebirthloop = Value
            while _G.autorebirthloop do wait()
                game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.5.1"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("RebirthService"):WaitForChild("RF"):WaitForChild("Rebirth"):InvokeServer()
            end
        end
    })

    local Toggle = Tab:CreateToggle({
        Name = "Teleport to the best area",
        CurrentValue = false,
        Flag = "ToggleBestArea",
        Callback = function(Value)
            _G.bestarealoop = Value
            while _G.bestarealoop do wait()
                game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-1205.55469, 806.610107, 932.413696)
            end
        end
    })

    local Toggle = Tab:CreateToggle({
        Name = "Auto Spin",
        CurrentValue = false,
        Flag = "ToggleAutoSpin",
        Callback = function(Value)
            _G.autospinloop = Value
            while _G.autospinloop do wait()
                game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.5.1"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("SpinningWheelService"):WaitForChild("RF"):WaitForChild("StartSpin"):InvokeServer()
            end
        end
    })

end)
