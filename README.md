local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local c = clonefunction
local cr = c(cloneref)
local v = cr(game:GetService("VoiceChatService"))
local i = cr(game:GetService("VoiceChatInternal"))
local f = cr(game:GetService("FeatureRestrictionManager"))
local fs = c(firesignal)

if not game:IsLoaded() then game.Loaded:Wait() end

local function vcbypass() pcall(function() v:rejoinVoice() end) end
local function vccrash() pcall(function() i:SetMicDevice("a","a") end) end
local function featureSpam()
    if fs then pcall(function() fs(f.FeatureTimeoutRestored,1) end) end
end

local player = Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hrp, hum
local function bindChar(ch)
    char = ch; hrp = ch:WaitForChild("HumanoidRootPart"); hum = ch:WaitForChild("Humanoid")
end
bindChar(char)
player.CharacterAdded:Connect(bindChar)

local bobSpeed, bobRange, forwardOffset = 20, 0.6, 0.7
local bobActive, targetHead, t = false, nil, 0

local function getClosestHead()
    local closest, best = nil, math.huge
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= player and p.Character then
            local head = p.Character:FindFirstChild("Head")
            local hrp2 = p.Character:FindFirstChild("HumanoidRootPart")
            if head and hrp2 then
                local d = (hrp.Position - hrp2.Position).Magnitude
                if d < best then best = d; closest = head end
            end
        end
    end
    return closest
end

local function setBobActive(state)
    bobActive = state
    if bobActive then
        targetHead = getClosestHead(); t = 0
        if hum then hum.PlatformStand = true end
    else
        if hum then hum.PlatformStand = false end
    end
end

UIS.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.Z then setBobActive(not bobActive) end
end)

RunService.Heartbeat:Connect(function(dt)
    if not bobActive or not hrp then return end
    if not targetHead or not targetHead.Parent then
        targetHead = getClosestHead(); if not targetHead then return end
    end
    t += dt * bobSpeed
    local forward = targetHead.CFrame.LookVector
    local pos = targetHead.Position + forward * forwardOffset + forward * (math.sin(t) * bobRange)
    hrp.CFrame = CFrame.new(pos, targetHead.Position)
end)

local tpTool = nil
local function giveTpTool()
    if tpTool and tpTool.Parent then tpTool:Destroy() end
    local mouse = player:GetMouse()
    tpTool = Instance.new("Tool")
    tpTool.RequiresHandle = false
    tpTool.Name = "Click Teleport"
    tpTool.Activated:Connect(function()
        local pos = mouse.Hit + Vector3.new(0, 2.5, 0)
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            player.Character.HumanoidRootPart.CFrame = CFrame.new(pos.X, pos.Y, pos.Z)
        end
    end)
    tpTool.Parent = player.Backpack
end
local function removeTpTool()
    if tpTool and tpTool.Parent then tpTool:Destroy() end
    tpTool = nil
end

local function clik()
    local s = Instance.new("Sound")
    s.SoundId = "rbxassetid://87152549167464"
    s.Parent = game.Workspace; s.Volume = 1.2; s.TimePosition = 0.1; s:Play()
    game:GetService("Debris"):AddItem(s, 3)
end

local animations = {
    {name="California\nGirls",id=124982597491660,speed=1,timepos=0,looped=true,freeze=false},
    {name="Helicopter",id=95301257497525,speed=1,timepos=0,looped=true,freeze=false},
    {name="Helicopter 2",id=122951149300674,speed=1,timepos=0,looped=true,freeze=false},
    {name="Helicopter 3",id=91257498644328,speed=1,timepos=0,looped=true,freeze=false},
    {name="Da Hood Dance",id=108171959207138,speed=1,timepos=0,looped=true,freeze=false},
    {name="Da Hood Stomp",id=115048845533448,speed=1.4,timepos=0,looped=true,freeze=false},
    {name="Flopping Fish",id=79075971527754,speed=1,timepos=0,looped=true,freeze=false},
    {name="Gangnam Style",id=100531289776679,speed=1,timepos=0,looped=true,freeze=false},
    {name="Caramelldansen",id=88315693621494,speed=1,timepos=0,looped=true,freeze=false},
    {name="Air Circle",id=94324173536622,speed=1,timepos=0,looped=true,freeze=false},
    {name="Heart Left",id=110936682778213,speed=0,timepos=0,looped=true,freeze=false},
    {name="Heart Right",id=84671941093489,speed=0,timepos=0,looped=true,freeze=false},
    {name="67",id=115439144505157,speed=1,timepos=0,looped=true,freeze=false},
    {name="6",id=115439144505157,speed=0,timepos=0.2,looped=false,freeze=false},
    {name="7",id=115439144505157,speed=0,timepos=1.2,looped=false,freeze=false},
    {name="Dog",id=78195344190486,speed=1,timepos=0,looped=true,freeze=false},
    {name="MM2 Zen",id=86872878957632,speed=1,timepos=0,looped=true,freeze=false},
    {name="Default Dance",id=88455578674030,speed=1,timepos=0,looped=true,freeze=false},
    {name="Sit",id=97185364700038,speed=1,timepos=0,looped=true,freeze=false},
    {name="Kazotsky Kick",id=119264600441310,speed=1,timepos=0,looped=true,freeze=false},
    {name="Fight Stance",id=116763940575803,speed=1,timepos=0,looped=true,freeze=false},
    {name="Oh Who Is You",id=81389876138766,speed=1,timepos=0,looped=true,freeze=false},
    {name="Sway Sit",id=130995344283026,speed=1,timepos=0,looped=true,freeze=false},
    {name="Sway Sit 2",id=131836270858895,speed=1,timepos=0,looped=true,freeze=false},
    {name="The Worm",id=90333292347820,speed=1,timepos=0,looped=true,freeze=false},
    {name="Snake",id=98476854035224,speed=1,timepos=0,looped=true,freeze=false},
    {name="Peter Griffin Death",id=129787664584610,speed=1,timepos=0,looped=true,freeze=false},
    {name="Walter Scene",id=113475147402830,speed=1,timepos=0,looped=true,freeze=false},
    {name="Cute Stomach Lay",id=80754582835479,speed=1,timepos=0,looped=true,freeze=false},
    {name="Shadow Dio Pose",id=92266904563270,speed=1,timepos=0,looped=true,freeze=false},
    {name="Jotaro Pose",id=122120443600865,speed=1,timepos=0,looped=true,freeze=false},
    {name="Jojo Pose",id=120629563851640,speed=1,timepos=0,looped=true,freeze=false},
    {name="Float Lay",id=77840765435893,speed=1,timepos=0,looped=true,freeze=false},
    {name="Biblically Accurate",id=109873544976020,speed=1,timepos=0,looped=true,freeze=false},
    {name="Headless",id=78837807518622,speed=1,timepos=0,looped=true,freeze=false},
    {name="ME!ME!ME!",id=103235915424832,speed=1,timepos=0,looped=true,freeze=false},
    {name="Plane",id=82135680487389,speed=1,timepos=0,looped=true,freeze=false},
    {name="XavierSoBased",id=90802740360125,speed=1,timepos=0,looped=true,freeze=false},
    {name="Chinese Dance",id=131758838511368,speed=1,timepos=0,looped=true,freeze=false},
    {name="Slickback",id=74288964113793,speed=1,timepos=0,looped=true,freeze=false},
    {name="Car",id=108747312576405,speed=1,timepos=0,looped=true,freeze=false},
    {name="Beat Da Koto Nai",id=93497729736287,speed=1,timepos=0,looped=true,freeze=false},
    {name="Tank",id=94915612757079,speed=1,timepos=0,looped=true,freeze=false},
    {name="Classic Walk",id=107806791584829,speed=1,timepos=0,looped=true,freeze=false},
    {name="Weird Creature",id=87025086742503,speed=1,timepos=0,looped=true,freeze=false},
    {name="Skibidi Toilet",id=127154705636043,speed=1,timepos=0,looped=true,freeze=false},
    {name="Rolling Crybaby",id=129699431093711,speed=1,timepos=0,looped=true,freeze=false},
    {name="Thinking",id=127088545449493,speed=1,timepos=0,looped=true,freeze=false},
    {name="Fake Death",id=88130117312312,speed=1,timepos=0,looped=false,freeze=true},
    {name="Laced",id=135611169366768,speed=1,timepos=0,looped=true,freeze=false},
    {name="Fit Check",id=81176957565811,speed=1,timepos=0,looped=true,freeze=false},
    {name="Surrender",id=100537772865440,speed=1,timepos=0,looped=true,freeze=false},
    {name="Assumptions",id=91294374426630,speed=1,timepos=0,looped=true,freeze=false},
    {name="Griddy",id=121966805049108,speed=1,timepos=0,looped=true,freeze=false},
    {name="Take The L",id=78653596566468,speed=1,timepos=0,looped=true,freeze=true},
    {name="Basketball Head Spin",id=92854797386719,speed=1,timepos=0,looped=true,freeze=false},
    {name="Parrot Dance",id=101810746304426,speed=1,timepos=0,looped=true,freeze=false},
    {name="Shot",id=102691551292124,speed=1,timepos=0,looped=false,freeze=true},
    {name="Ragdoll",id=136224735234038,speed=1,timepos=0,looped=false,freeze=true},
    {name="Sad Sit",id=100798804992348,speed=1,timepos=0,looped=true,freeze=false},
    {name="Soda Pop",id=105459130960429,speed=1,timepos=0,looped=true,freeze=false},
    {name="Billy Bounce",id=137501135905857,speed=1,timepos=0,looped=true,freeze=false},
    {name="Ballin",id=119242308765484,speed=1,timepos=0,looped=true,freeze=false},
    {name="Jackhammer",id=91423662648449,speed=1,timepos=0,looped=true,freeze=false},
    {name="Monster Mash",id=137883764619555,speed=1,timepos=0,looped=true,freeze=false},
    {name="Fumo Plush",id=107217181254431,speed=1,timepos=0,looped=true,freeze=false},
    {name="Rizz Backflip",id=131205329995035,speed=1,timepos=0,looped=true,freeze=false},
    {name="Float",id=89523370947906,speed=1,timepos=0,looped=true,freeze=false},
    {name="Hi",id=103041144411206,speed=1,timepos=0,looped=false,freeze=true},
    {name="Posessed",id=90708290447388,speed=1,timepos=0,looped=true,freeze=false},
    {name="Fuck you!",id=98289978017308,speed=1,timepos=0,looped=true,freeze=false},
    {name="Silver Surfer",id=100663712757148,speed=0.8,timepos=0,looped=true,freeze=false},
    {name="Tall Thing Idk",id=118864464720628,speed=1,timepos=0,looped=true,freeze=false},
    {name="Cat Sit",id=99424293618796,speed=1,timepos=0,looped=true,freeze=false},
    {name="Black Flash",id=104767795538635,speed=1,timepos=0,looped=true,freeze=false},
}
local activeTracks = {}

-- helpers
local function newCorner(r,p) local co=Instance.new("UICorner",p);co.CornerRadius=UDim.new(0,r) end
local function newStroke(col,tr,th,p) local s=Instance.new("UIStroke",p);s.Color=col;s.Transparency=tr;s.Thickness=th;return s end
local function newPad(t2,b2,l2,r2,p) local pad=Instance.new("UIPadding",p);pad.PaddingTop=UDim.new(0,t2);pad.PaddingBottom=UDim.new(0,b2);pad.PaddingLeft=UDim.new(0,l2);pad.PaddingRight=UDim.new(0,r2) end

-- GUIs
local gui = Instance.new("ScreenGui")
gui.Name="PapayaHub";gui.ResetOnSpawn=false;gui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling;gui.Enabled=false
if RunService:IsStudio() then gui.Parent=player:WaitForChild("PlayerGui")
else gui.Parent=gethui and gethui() or game:GetService("CoreGui") end

local pillGui = Instance.new("ScreenGui")
pillGui.Name="PapayaHubPill";pillGui.ResetOnSpawn=false;pillGui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling;pillGui.Enabled=false
if RunService:IsStudio() then pillGui.Parent=player:WaitForChild("PlayerGui")
else pillGui.Parent=gethui and gethui() or game:GetService("CoreGui") end

local loadGui = Instance.new("ScreenGui")
loadGui.Name="PapayaHubLoader";loadGui.ResetOnSpawn=false;loadGui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling;loadGui.DisplayOrder=999
if RunService:IsStudio() then loadGui.Parent=player:WaitForChild("PlayerGui")
else loadGui.Parent=gethui and gethui() or game:GetService("CoreGui") end

-----------------------------------------------------------------------
-- LOADING SCREEN
-----------------------------------------------------------------------
local loadFrame = Instance.new("Frame",loadGui)
loadFrame.Size=UDim2.new(1,0,1,0);loadFrame.BackgroundColor3=Color3.fromRGB(7,7,14);loadFrame.BorderSizePixel=0;loadFrame.ZIndex=999

local hubImg=Instance.new("ImageLabel",loadFrame)
hubImg.Size=UDim2.new(0,148,0,178);hubImg.Position=UDim2.new(0.5,-74,0.26,-89)
hubImg.BackgroundTransparency=1;hubImg.Image="rbxassetid://83629630414088";hubImg.ScaleType=Enum.ScaleType.Fit;hubImg.ZIndex=1001;newCorner(12,hubImg)

local imgBorder=Instance.new("Frame",loadFrame)
imgBorder.Size=UDim2.new(0,158,0,188);imgBorder.Position=UDim2.new(0.5,-79,0.26,-94)
imgBorder.BackgroundTransparency=1;imgBorder.BorderSizePixel=0;imgBorder.ZIndex=1000;newCorner(14,imgBorder)
local imgStroke=newStroke(Color3.fromRGB(251,113,133),0.4,1.5,imgBorder)
TweenService:Create(imgStroke,TweenInfo.new(1.2,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut,-1,true),
    {Transparency=0,Color=Color3.fromRGB(251,191,36)}):Play()
TweenService:Create(hubImg,TweenInfo.new(1.5,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut,-1,true),
    {Position=UDim2.new(0.5,-74,0.26,-97)}):Play()

local loadTitle=Instance.new("TextLabel",loadFrame)
loadTitle.Size=UDim2.new(0,300,0,32);loadTitle.Position=UDim2.new(0.5,-150,0.61,0)
loadTitle.BackgroundTransparency=1;loadTitle.Text="Papaya Hub";loadTitle.Font=Enum.Font.GothamBold
loadTitle.TextSize=22;loadTitle.TextColor3=Color3.fromRGB(251,113,133);loadTitle.ZIndex=1001

local loadSub=Instance.new("TextLabel",loadFrame)
loadSub.Size=UDim2.new(0,300,0,14);loadSub.Position=UDim2.new(0.5,-150,0.665,0)
loadSub.BackgroundTransparency=1;loadSub.Text="LOADING EXPERIENCE"
loadSub.Font=Enum.Font.Code;loadSub.TextSize=9;loadSub.TextColor3=Color3.fromRGB(30,41,59);loadSub.ZIndex=1001

local progTrack=Instance.new("Frame",loadFrame)
progTrack.Size=UDim2.new(0,240,0,2);progTrack.Position=UDim2.new(0.5,-120,0.715,0)
progTrack.BackgroundColor3=Color3.fromRGB(255,255,255);progTrack.BackgroundTransparency=0.94
progTrack.BorderSizePixel=0;progTrack.ZIndex=1001;newCorner(99,progTrack)

local progFill=Instance.new("Frame",progTrack)
progFill.Size=UDim2.new(0,0,1,0);progFill.BackgroundColor3=Color3.fromRGB(251,113,133)
progFill.BorderSizePixel=0;progFill.ZIndex=1002;newCorner(99,progFill)

local stepLbl=Instance.new("TextLabel",loadFrame)
stepLbl.Size=UDim2.new(0,240,0,14);stepLbl.Position=UDim2.new(0.5,-120,0.735,0)
stepLbl.BackgroundTransparency=1;stepLbl.Text="initializing..."
stepLbl.Font=Enum.Font.Code;stepLbl.TextSize=10;stepLbl.TextColor3=Color3.fromRGB(71,85,105);stepLbl.ZIndex=1001

local pctLbl=Instance.new("TextLabel",loadFrame)
pctLbl.Size=UDim2.new(0,240,0,14);pctLbl.Position=UDim2.new(0.5,-120,0.735,0)
pctLbl.BackgroundTransparency=1;pctLbl.Text="0%"
pctLbl.Font=Enum.Font.Code;pctLbl.TextSize=10;pctLbl.TextColor3=Color3.fromRGB(51,65,85)
pctLbl.TextXAlignment=Enum.TextXAlignment.Right;pctLbl.ZIndex=1001

local scanLine=Instance.new("Frame",loadFrame)
scanLine.Size=UDim2.new(1,0,0,1);scanLine.BackgroundColor3=Color3.fromRGB(251,113,133)
scanLine.BackgroundTransparency=0.75;scanLine.BorderSizePixel=0;scanLine.ZIndex=1003
local function runScan()
    scanLine.Position=UDim2.new(0,0,0,0)
    local tw=TweenService:Create(scanLine,TweenInfo.new(3,Enum.EasingStyle.Linear),{Position=UDim2.new(0,0,1,0)})
    tw:Play();tw.Completed:Connect(function() task.spawn(runScan) end)
end
task.spawn(runScan)

local loadSteps = {
    {txt="auto-loading system broken...", pct=0.14},
    {txt="auto-loading infinite yield...", pct=0.30},
    {txt="checking vc services...", pct=0.46},
    {txt="loading animation library...", pct=0.62},
    {txt="setting up tp tool...", pct=0.78},
    {txt="applying fuck face module...", pct=0.92},
    {txt="launching papaya hub...", pct=1.0},
}

local function runLoader(onDone)
    task.wait(0.3)
    for _, step in ipairs(loadSteps) do
        stepLbl.Text = step.txt
        pctLbl.Text = math.round(step.pct * 100).."%"
        TweenService:Create(progFill,TweenInfo.new(0.4,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),
            {Size=UDim2.new(step.pct,0,1,0)}):Play()
        task.wait(step.pct == 1.0 and 0.7 or 0.46)
    end
    task.wait(0.25)
    TweenService:Create(loadFrame,TweenInfo.new(0.7,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{BackgroundTransparency=1}):Play()
    for _,obj in ipairs(loadFrame:GetDescendants()) do
        pcall(function()
            if obj:IsA("TextLabel") then TweenService:Create(obj,TweenInfo.new(0.5),{TextTransparency=1}):Play()
            elseif obj:IsA("ImageLabel") then TweenService:Create(obj,TweenInfo.new(0.5),{ImageTransparency=1}):Play()
            elseif obj:IsA("Frame") then TweenService:Create(obj,TweenInfo.new(0.5),{BackgroundTransparency=1}):Play() end
        end)
    end
    task.wait(0.75); loadGui:Destroy()
    if onDone then onDone() end
end

-----------------------------------------------------------------------
-- PILL
-----------------------------------------------------------------------
local pill=Instance.new("Frame",pillGui)
pill.Size=UDim2.new(0,130,0,68);pill.Position=UDim2.new(1,-144,0,12)
pill.BackgroundColor3=Color3.fromRGB(11,11,19);pill.BackgroundTransparency=0.08;pill.BorderSizePixel=0
newCorner(10,pill);newStroke(Color3.fromRGB(255,255,255),0.92,1,pill);newPad(8,8,12,12,pill)
local pList=Instance.new("UIListLayout",pill);pList.SortOrder=Enum.SortOrder.LayoutOrder;pList.Padding=UDim.new(0,3)

local pTitle=Instance.new("TextLabel",pill);pTitle.Size=UDim2.new(1,0,0,14);pTitle.BackgroundTransparency=1
pTitle.Text="Papaya Hub";pTitle.Font=Enum.Font.GothamBold;pTitle.TextSize=11
pTitle.TextColor3=Color3.fromRGB(251,113,133);pTitle.TextXAlignment=Enum.TextXAlignment.Left;pTitle.LayoutOrder=1

local pFpsRow=Instance.new("Frame",pill);pFpsRow.Size=UDim2.new(1,0,0,11);pFpsRow.BackgroundTransparency=1;pFpsRow.LayoutOrder=2
local pFpsDot=Instance.new("Frame",pFpsRow);pFpsDot.Size=UDim2.new(0,5,0,5);pFpsDot.Position=UDim2.new(0,0,0.5,-2)
pFpsDot.BackgroundColor3=Color3.fromRGB(52,211,153);pFpsDot.BorderSizePixel=0;newCorner(99,pFpsDot)
local pFpsTxt=Instance.new("TextLabel",pFpsRow);pFpsTxt.Size=UDim2.new(1,-10,1,0);pFpsTxt.Position=UDim2.new(0,10,0,0)
pFpsTxt.BackgroundTransparency=1;pFpsTxt.Text="60 fps";pFpsTxt.Font=Enum.Font.Code;pFpsTxt.TextSize=10
pFpsTxt.TextColor3=Color3.fromRGB(148,163,184);pFpsTxt.TextXAlignment=Enum.TextXAlignment.Left

local pReopen=Instance.new("TextButton",pill);pReopen.Size=UDim2.new(1,0,0,12);pReopen.BackgroundTransparency=1
pReopen.Text="▶ reopen";pReopen.Font=Enum.Font.Code;pReopen.TextSize=8
pReopen.TextColor3=Color3.fromRGB(51,65,85);pReopen.TextXAlignment=Enum.TextXAlignment.Left;pReopen.LayoutOrder=3

-----------------------------------------------------------------------
-- MAIN FRAME
-----------------------------------------------------------------------
local cam = workspace.CurrentCamera
local FW, FH = 700, 420

local frame=Instance.new("Frame",gui)
frame.Size=UDim2.new(0,FW,0,FH)
frame.Position=UDim2.new(0,(cam.ViewportSize.X-FW)/2,0,(cam.ViewportSize.Y-FH)/2-40)
frame.BackgroundColor3=Color3.fromRGB(11,11,19);frame.BackgroundTransparency=0.06;frame.BorderSizePixel=0;frame.ClipsDescendants=true
newCorner(16,frame);newStroke(Color3.fromRGB(255,255,255),0.93,1,frame)

local fList=Instance.new("UIListLayout",frame);fList.SortOrder=Enum.SortOrder.LayoutOrder

-- TOPBAR
local topBar=Instance.new("Frame",frame);topBar.Size=UDim2.new(1,0,0,44);topBar.BackgroundTransparency=1;topBar.BorderSizePixel=0;topBar.LayoutOrder=0
newPad(0,0,16,16,topBar)
local topLayout=Instance.new("UIListLayout",topBar);topLayout.FillDirection=Enum.FillDirection.Horizontal;topLayout.VerticalAlignment=Enum.VerticalAlignment.Center

local hubTitleLbl=Instance.new("TextLabel",topBar);hubTitleLbl.Size=UDim2.new(0,140,1,0)
hubTitleLbl.BackgroundTransparency=1;hubTitleLbl.Text="🍈 Papaya Hub"
hubTitleLbl.Font=Enum.Font.GothamBold;hubTitleLbl.TextSize=14;hubTitleLbl.TextColor3=Color3.fromRGB(251,113,133)
hubTitleLbl.TextXAlignment=Enum.TextXAlignment.Left;hubTitleLbl.LayoutOrder=1

local statusPill=Instance.new("Frame",topBar);statusPill.Size=UDim2.new(0,160,0,24);statusPill.BackgroundColor3=Color3.fromRGB(255,255,255);statusPill.BackgroundTransparency=0.97;statusPill.BorderSizePixel=0;statusPill.LayoutOrder=2
newCorner(99,statusPill);newStroke(Color3.fromRGB(255,255,255),0.94,1,statusPill)
local spLayout=Instance.new("UIListLayout",statusPill);spLayout.FillDirection=Enum.FillDirection.Horizontal;spLayout.VerticalAlignment=Enum.VerticalAlignment.Center;spLayout.Padding=UDim.new(0,6)
newPad(0,0,10,10,statusPill)
local sDot=Instance.new("Frame",statusPill);sDot.Size=UDim2.new(0,6,0,6);sDot.BackgroundColor3=Color3.fromRGB(30,41,59);sDot.BorderSizePixel=0;newCorner(99,sDot)
local sTxt=Instance.new("TextLabel",statusPill);sTxt.Size=UDim2.new(0,130,1,0);sTxt.BackgroundTransparency=1;sTxt.Text="idle";sTxt.Font=Enum.Font.Code;sTxt.TextSize=10;sTxt.TextColor3=Color3.fromRGB(51,65,85);sTxt.TextXAlignment=Enum.TextXAlignment.Left

local spacer=Instance.new("Frame",topBar);spacer.Size=UDim2.new(1,-420,1,0);spacer.BackgroundTransparency=1;spacer.LayoutOrder=3

local fpsPill=Instance.new("Frame",topBar);fpsPill.Size=UDim2.new(0,80,0,24);fpsPill.BackgroundColor3=Color3.fromRGB(255,255,255);fpsPill.BackgroundTransparency=0.97;fpsPill.BorderSizePixel=0;fpsPill.LayoutOrder=4
newCorner(99,fpsPill);newStroke(Color3.fromRGB(255,255,255),0.94,1,fpsPill)
local fpsLayout=Instance.new("UIListLayout",fpsPill);fpsLayout.FillDirection=Enum.FillDirection.Horizontal;fpsLayout.VerticalAlignment=Enum.VerticalAlignment.Center;fpsLayout.Padding=UDim.new(0,5)
newPad(0,0,8,8,fpsPill)
local fpsDot=Instance.new("Frame",fpsPill);fpsDot.Size=UDim2.new(0,5,0,5);fpsDot.BackgroundColor3=Color3.fromRGB(52,211,153);fpsDot.BorderSizePixel=0;newCorner(99,fpsDot)
local fpsTxt=Instance.new("TextLabel",fpsPill);fpsTxt.Size=UDim2.new(0,56,1,0);fpsTxt.BackgroundTransparency=1;fpsTxt.Text="60 fps";fpsTxt.Font=Enum.Font.Code;fpsTxt.TextSize=10;fpsTxt.TextColor3=Color3.fromRGB(52,211,153);fpsTxt.TextXAlignment=Enum.TextXAlignment.Left

local ctrlPad=Instance.new("Frame",topBar);ctrlPad.Size=UDim2.new(0,48,1,0);ctrlPad.BackgroundTransparency=1;ctrlPad.LayoutOrder=5;newPad(0,0,8,0,ctrlPad)
local ctrlLayout=Instance.new("UIListLayout",ctrlPad);ctrlLayout.FillDirection=Enum.FillDirection.Horizontal;ctrlLayout.VerticalAlignment=Enum.VerticalAlignment.Center;ctrlLayout.Padding=UDim.new(0,5)

local function makeCtrl(text,col,order)
    local b=Instance.new("TextButton",ctrlPad);b.Size=UDim2.new(0,18,0,18);b.BackgroundColor3=col
    b.BackgroundTransparency=0.88;b.BorderSizePixel=0;b.Text=text;b.Font=Enum.Font.Code;b.TextSize=9
    b.TextColor3=col;b.LayoutOrder=order;newCorner(5,b);newStroke(col,0.75,1,b)
    b.MouseEnter:Connect(function() TweenService:Create(b,TweenInfo.new(.15),{BackgroundTransparency=0.7}):Play() end)
    b.MouseLeave:Connect(function() TweenService:Create(b,TweenInfo.new(.15),{BackgroundTransparency=0.88}):Play() end)
    return b
end
local minBtn=makeCtrl("−",Color3.fromRGB(251,191,36),1)
local closeBtn=makeCtrl("×",Color3.fromRGB(248,113,113),2)

local topDiv=Instance.new("Frame",frame);topDiv.Size=UDim2.new(1,0,0,1);topDiv.BackgroundColor3=Color3.fromRGB(255,255,255);topDiv.BackgroundTransparency=0.94;topDiv.BorderSizePixel=0;topDiv.LayoutOrder=1

-- NAV TABS
local navBar=Instance.new("Frame",frame);navBar.Size=UDim2.new(1,0,0,38);navBar.BackgroundTransparency=1;navBar.BorderSizePixel=0;navBar.LayoutOrder=2
newPad(0,0,10,10,navBar)
local navLayout=Instance.new("UIListLayout",navBar);navLayout.FillDirection=Enum.FillDirection.Horizontal;navLayout.VerticalAlignment=Enum.VerticalAlignment.Center;navLayout.Padding=UDim.new(0,4)

local navDiv=Instance.new("Frame",frame);navDiv.Size=UDim2.new(1,0,0,1);navDiv.BackgroundColor3=Color3.fromRGB(255,255,255);navDiv.BackgroundTransparency=0.94;navDiv.BorderSizePixel=0;navDiv.LayoutOrder=3

local tabDefs={{name="actions",label="⚡ actions"},{name="scripts",label="📜 scripts"},{name="tp",label="🎯 tp tool"},{name="bobber",label="😈 fuck face"},{name="anims",label="💃 anims"}}
local tabBtns={}
local activeTab="actions"

for idx,def in ipairs(tabDefs) do
    local b=Instance.new("TextButton",navBar)
    b.Size=UDim2.new(0,0,0,28);b.AutomaticSize=Enum.AutomaticSize.X
    b.BackgroundColor3=Color3.fromRGB(255,255,255);b.BackgroundTransparency=1;b.BorderSizePixel=0
    b.Text=def.label;b.Font=Enum.Font.Code;b.TextSize=10;b.TextColor3=Color3.fromRGB(51,65,85);b.LayoutOrder=idx
    newCorner(7,b);newPad(0,0,12,12,b)
    tabBtns[def.name]=b
end

-- CONTENT AREA
local contentArea=Instance.new("Frame",frame);contentArea.Size=UDim2.new(1,0,0,FH-86);contentArea.BackgroundTransparency=1;contentArea.BorderSizePixel=0;contentArea.LayoutOrder=4;contentArea.ClipsDescendants=true

local contentPanels={}

local statusThread
local function setStatus(text, color)
    sDot.BackgroundColor3=color;sTxt.Text=text;sTxt.TextColor3=Color3.fromRGB(226,232,240)
    if statusThread then task.cancel(statusThread) end
    statusThread=task.delay(2.5,function()
        sDot.BackgroundColor3=Color3.fromRGB(30,41,59);sTxt.Text="idle";sTxt.TextColor3=Color3.fromRGB(51,65,85)
    end)
end

local function newPanel(name)
    local p=Instance.new("Frame",contentArea)
    p.Size=UDim2.new(1,0,1,0);p.BackgroundTransparency=1;p.BorderSizePixel=0;p.Visible=false
    contentPanels[name]=p
    return p
end

local function newScroll(parent)
    local sf=Instance.new("ScrollingFrame",parent)
    sf.Size=UDim2.new(1,0,1,0);sf.CanvasSize=UDim2.new(0,0,0,0)
    sf.ScrollBarThickness=3;sf.ScrollBarImageColor3=Color3.fromRGB(255,255,255);sf.ScrollBarImageTransparency=0.88
    sf.BackgroundTransparency=1;sf.BorderSizePixel=0
    local l=Instance.new("UIListLayout",sf);l.SortOrder=Enum.SortOrder.LayoutOrder;l.Padding=UDim.new(0,8)
    newPad(12,12,14,14,sf)
    l:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function() sf.CanvasSize=UDim2.new(0,0,0,l.AbsoluteContentSize.Y+24) end)
    return sf,l
end

local function makeLabel(parent,text,order)
    local l=Instance.new("TextLabel",parent);l.Size=UDim2.new(1,0,0,14);l.BackgroundTransparency=1;l.Text=text;l.Font=Enum.Font.Code;l.TextSize=8;l.TextColor3=Color3.fromRGB(30,41,59);l.TextXAlignment=Enum.TextXAlignment.Left;l.LayoutOrder=order
end

local function switchTab(name)
    for k,p in pairs(contentPanels) do p.Visible=(k==name) end
    for k,b in pairs(tabBtns) do
        if k==name then
            b.BackgroundTransparency=0.9;b.TextColor3=Color3.fromRGB(226,232,240)
        else
            b.BackgroundTransparency=1;b.TextColor3=Color3.fromRGB(51,65,85)
        end
    end
    activeTab=name
end

for k,b in pairs(tabBtns) do
    local kc=k
    b.MouseButton1Click:Connect(function() clik();switchTab(kc) end)
end

local function makeActionCard(parent,label,iconChar,iconBg,iconCol,order,cb)
    local btn=Instance.new("TextButton",parent)
    btn.Size=UDim2.new(1,0,1,0);btn.BackgroundColor3=Color3.fromRGB(255,255,255);btn.BackgroundTransparency=0.97;btn.BorderSizePixel=0;btn.Text="";btn.LayoutOrder=order
    newCorner(10,btn);newStroke(Color3.fromRGB(255,255,255),0.94,1,btn)
    local vl=Instance.new("UIListLayout",btn);vl.SortOrder=Enum.SortOrder.LayoutOrder;vl.HorizontalAlignment=Enum.HorizontalAlignment.Left;vl.Padding=UDim.new(0,4)
    newPad(12,10,12,12,btn)
    local ico=Instance.new("Frame",btn);ico.Size=UDim2.new(0,28,0,28);ico.BackgroundColor3=iconBg;ico.BorderSizePixel=0;ico.LayoutOrder=1;newCorner(7,ico)
    local it=Instance.new("TextLabel",ico);it.Size=UDim2.new(1,0,1,0);it.BackgroundTransparency=1;it.Text=iconChar;it.Font=Enum.Font.Code;it.TextSize=13;it.TextColor3=iconCol
    local lt=Instance.new("TextLabel",btn);lt.Size=UDim2.new(1,0,0,14);lt.BackgroundTransparency=1;lt.Text=label;lt.Font=Enum.Font.Code;lt.TextSize=10;lt.TextColor3=Color3.fromRGB(100,116,139);lt.TextXAlignment=Enum.TextXAlignment.Left;lt.LayoutOrder=2
    btn.MouseEnter:Connect(function() TweenService:Create(btn,TweenInfo.new(.15),{BackgroundTransparency=.93}):Play();lt.TextColor3=Color3.fromRGB(226,232,240) end)
    btn.MouseLeave:Connect(function() TweenService:Create(btn,TweenInfo.new(.15),{BackgroundTransparency=.97}):Play();lt.TextColor3=Color3.fromRGB(100,116,139) end)
    btn.MouseButton1Click:Connect(function() clik();TweenService:Create(btn,TweenInfo.new(.08),{BackgroundTransparency=.88}):Play();task.delay(.12,function() TweenService:Create(btn,TweenInfo.new(.15),{BackgroundTransparency=.97}):Play() end);cb() end)
end

-- ACTIONS PANEL
do
    local p=newPanel("actions");local sf,_=newScroll(p)
    makeLabel(sf,"VC ACTIONS",1)
    local gf=Instance.new("Frame",sf);gf.Size=UDim2.new(1,0,0,1);gf.BackgroundTransparency=1;gf.AutomaticSize=Enum.AutomaticSize.Y;gf.LayoutOrder=2;gf.BorderSizePixel=0
    local gl=Instance.new("UIGridLayout",gf);gl.CellPadding=UDim2.new(0,8,0,8);gl.CellSize=UDim2.new(1/3,-8,0,78);gl.SortOrder=Enum.SortOrder.LayoutOrder
    makeActionCard(gf,"vc bypass","▶",Color3.fromRGB(8,36,50),Color3.fromRGB(56,189,248),1,function() setStatus("vc bypass → fired",Color3.fromRGB(56,189,248));vcbypass() end)
    makeActionCard(gf,"vc crash","■",Color3.fromRGB(50,8,8),Color3.fromRGB(248,113,113),2,function() setStatus("vc crash → fired",Color3.fromRGB(248,113,113));vccrash() end)
    makeActionCard(gf,"feature spam","◆",Color3.fromRGB(36,20,56),Color3.fromRGB(167,139,250),3,function() setStatus("feature spam → fired",Color3.fromRGB(167,139,250));featureSpam() end)
    makeLabel(sf,"AUTO-LOADED SCRIPTS",3)
    local ar=Instance.new("Frame",sf);ar.Size=UDim2.new(1,0,0,1);ar.BackgroundTransparency=1;ar.AutomaticSize=Enum.AutomaticSize.Y;ar.LayoutOrder=4;ar.BorderSizePixel=0
    local arl=Instance.new("UIGridLayout",ar);arl.CellPadding=UDim2.new(0,8,0,8);arl.CellSize=UDim2.new(0.5,-8,0,80);arl.SortOrder=Enum.SortOrder.LayoutOrder
    local function makeAutoCard(parent,title,desc,order)
        local f=Instance.new("Frame",parent);f.Size=UDim2.new(1,0,1,0);f.BackgroundColor3=Color3.fromRGB(52,211,153);f.BackgroundTransparency=0.95;f.BorderSizePixel=0;f.LayoutOrder=order
        newCorner(10,f);newStroke(Color3.fromRGB(52,211,153),0.85,1,f);newPad(12,10,12,12,f)
        local fl=Instance.new("UIListLayout",f);fl.SortOrder=Enum.SortOrder.LayoutOrder;fl.Padding=UDim.new(0,3)
        local tl=Instance.new("TextLabel",f);tl.Size=UDim2.new(1,0,0,14);tl.BackgroundTransparency=1;tl.Text=title;tl.Font=Enum.Font.GothamBold;tl.TextSize=10;tl.TextColor3=Color3.fromRGB(52,211,153);tl.TextXAlignment=Enum.TextXAlignment.Left;tl.LayoutOrder=1
        local dl=Instance.new("TextLabel",f);dl.Size=UDim2.new(1,0,0,28);dl.BackgroundTransparency=1;dl.Text=desc;dl.Font=Enum.Font.Code;dl.TextSize=9;dl.TextColor3=Color3.fromRGB(71,85,105);dl.TextXAlignment=Enum.TextXAlignment.Left;dl.TextWrapped=true;dl.LayoutOrder=2
        local lr=Instance.new("Frame",f);lr.Size=UDim2.new(1,0,0,12);lr.BackgroundTransparency=1;lr.LayoutOrder=3
        local led=Instance.new("Frame",lr);led.Size=UDim2.new(0,6,0,6);led.Position=UDim2.new(0,0,0.5,-3);led.BackgroundColor3=Color3.fromRGB(52,211,153);led.BorderSizePixel=0;newCorner(99,led)
        local st=Instance.new("TextLabel",lr);st.Size=UDim2.new(1,-12,1,0);st.Position=UDim2.new(0,12,0,0);st.BackgroundTransparency=1;st.Text="loaded";st.Font=Enum.Font.Code;st.TextSize=9;st.TextColor3=Color3.fromRGB(52,211,153);st.TextXAlignment=Enum.TextXAlignment.Left
    end
    makeAutoCard(ar,"System Broken","temphubb exploit — auto-run on launch",1)
    makeAutoCard(ar,"Infinite Yield","admin commands — auto-run on launch",2)
end

-- SCRIPTS PANEL
do
    local p=newPanel("scripts");local sf,_=newScroll(p)
    makeLabel(sf,"MANUAL SCRIPTS",1)
    local gf=Instance.new("Frame",sf);gf.Size=UDim2.new(1,0,0,1);gf.BackgroundTransparency=1;gf.AutomaticSize=Enum.AutomaticSize.Y;gf.LayoutOrder=2;gf.BorderSizePixel=0
    local gl=Instance.new("UIGridLayout",gf);gl.CellPadding=UDim2.new(0,8,0,8);gl.CellSize=UDim2.new(1/3,-8,0,78);gl.SortOrder=Enum.SortOrder.LayoutOrder
    makeActionCard(gf,"jerk off","▲",Color3.fromRGB(50,18,24),Color3.fromRGB(251,113,133),1,function()
        setStatus("jerk off → loading",Color3.fromRGB(251,113,133))
        task.spawn(function() local ok=pcall(function() loadstring(game:HttpGet("https://pastefy.app/YZoglOyJ/raw"))() end);if ok then setStatus("loaded",Color3.fromRGB(52,211,153)) else setStatus("failed",Color3.fromRGB(248,113,113)) end end)
    end)
    makeActionCard(gf,"system broken","↺",Color3.fromRGB(13,40,30),Color3.fromRGB(52,211,153),2,function()
        setStatus("system broken → loading",Color3.fromRGB(52,211,153))
        task.spawn(function() pcall(function() loadstring(game:HttpGet("https://raw.githubusercontent.com/temphubb-hub/systembroken/refs/heads/main/sbroken"))() end) end)
    end)
    makeActionCard(gf,"infinite yield","∞",Color3.fromRGB(8,36,50),Color3.fromRGB(56,189,248),3,function()
        setStatus("infinite yield → loading",Color3.fromRGB(56,189,248))
        task.spawn(function() pcall(function() loadstring(game:HttpGet("https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source"))() end) end)
    end)
end

-- TP PANEL
do
    local p=newPanel("tp");local sf,_=newScroll(p)
    local infoCard=Instance.new("Frame",sf);infoCard.Size=UDim2.new(1,0,0,1);infoCard.BackgroundColor3=Color3.fromRGB(125,211,252);infoCard.BackgroundTransparency=0.95;infoCard.BorderSizePixel=0;infoCard.LayoutOrder=1;infoCard.AutomaticSize=Enum.AutomaticSize.Y
    newCorner(10,infoCard);newStroke(Color3.fromRGB(125,211,252),0.85,1,infoCard);newPad(12,12,14,14,infoCard)
    local icList=Instance.new("UIListLayout",infoCard);icList.Padding=UDim.new(0,5)
    local icTitle=Instance.new("TextLabel",infoCard);icTitle.Size=UDim2.new(1,0,0,14);icTitle.BackgroundTransparency=1;icTitle.Text="CLICK TELEPORT";icTitle.Font=Enum.Font.GothamBold;icTitle.TextSize=10;icTitle.TextColor3=Color3.fromRGB(125,211,252);icTitle.TextXAlignment=Enum.TextXAlignment.Left;icTitle.LayoutOrder=1
    local function tpRow(txt,order)
        local r=Instance.new("Frame",infoCard);r.Size=UDim2.new(1,0,0,14);r.BackgroundTransparency=1;r.LayoutOrder=order
        local d=Instance.new("Frame",r);d.Size=UDim2.new(0,4,0,4);d.Position=UDim2.new(0,0,0.5,-2);d.BackgroundColor3=Color3.fromRGB(125,211,252);d.BorderSizePixel=0;newCorner(99,d)
        local tl=Instance.new("TextLabel",r);tl.Size=UDim2.new(1,-9,1,0);tl.Position=UDim2.new(0,9,0,0);tl.BackgroundTransparency=1;tl.Text=txt;tl.Font=Enum.Font.Code;tl.TextSize=9;tl.TextColor3=Color3.fromRGB(100,116,139);tl.TextXAlignment=Enum.TextXAlignment.Left
    end
    tpRow("equip from backpack then click any surface",2)
    tpRow("spawns +2.5 studs above the hit position",3)
    tpRow("remove the tool to disable teleporting",4)
    local tpLedRow=Instance.new("Frame",infoCard);tpLedRow.Size=UDim2.new(1,0,0,14);tpLedRow.BackgroundTransparency=1;tpLedRow.LayoutOrder=5
    local tpLed=Instance.new("Frame",tpLedRow);tpLed.Size=UDim2.new(0,6,0,6);tpLed.Position=UDim2.new(0,0,0.5,-3);tpLed.BackgroundColor3=Color3.fromRGB(30,41,59);tpLed.BorderSizePixel=0;newCorner(99,tpLed)
    local tpStateTxt=Instance.new("TextLabel",tpLedRow);tpStateTxt.Size=UDim2.new(1,-11,1,0);tpStateTxt.Position=UDim2.new(0,11,0,0);tpStateTxt.BackgroundTransparency=1;tpStateTxt.Text="tool not equipped";tpStateTxt.Font=Enum.Font.Code;tpStateTxt.TextSize=9;tpStateTxt.TextColor3=Color3.fromRGB(51,65,85);tpStateTxt.TextXAlignment=Enum.TextXAlignment.Left

    -- toggle button
    local tpTogBtn=Instance.new("TextButton",sf);tpTogBtn.Size=UDim2.new(0,200,0,38);tpTogBtn.BackgroundColor3=Color3.fromRGB(255,255,255);tpTogBtn.BackgroundTransparency=0.97;tpTogBtn.BorderSizePixel=0;tpTogBtn.Text="";tpTogBtn.LayoutOrder=2
    newCorner(9,tpTogBtn);local tpAS=newStroke(Color3.fromRGB(255,255,255),0.94,1,tpTogBtn);newPad(0,0,12,12,tpTogBtn)
    local tpTL=Instance.new("UIListLayout",tpTogBtn);tpTL.FillDirection=Enum.FillDirection.Horizontal;tpTL.VerticalAlignment=Enum.VerticalAlignment.Center;tpTL.Padding=UDim.new(0,8)
    local knob=Instance.new("Frame",tpTogBtn);knob.Size=UDim2.new(0,26,0,14);knob.BackgroundColor3=Color3.fromRGB(255,255,255);knob.BackgroundTransparency=0.85;knob.BorderSizePixel=0;newCorner(99,knob)
    local knobDot=Instance.new("Frame",knob);knobDot.Size=UDim2.new(0,10,0,10);knobDot.Position=UDim2.new(0,2,0.5,-5);knobDot.BackgroundColor3=Color3.fromRGB(71,85,105);knobDot.BorderSizePixel=0;newCorner(99,knobDot)
    local tpALt=Instance.new("TextLabel",tpTogBtn);tpALt.Size=UDim2.new(0,130,1,0);tpALt.BackgroundTransparency=1;tpALt.Text="give tp tool";tpALt.Font=Enum.Font.Code;tpALt.TextSize=11;tpALt.TextColor3=Color3.fromRGB(148,163,184);tpALt.TextXAlignment=Enum.TextXAlignment.Left
    tpTogBtn.MouseEnter:Connect(function() TweenService:Create(tpTogBtn,TweenInfo.new(.15),{BackgroundTransparency=.93}):Play() end)
    tpTogBtn.MouseLeave:Connect(function() TweenService:Create(tpTogBtn,TweenInfo.new(.15),{BackgroundTransparency=.97}):Play() end)
    local tpActive=false
    tpTogBtn.MouseButton1Click:Connect(function()
        clik();tpActive=not tpActive
        if tpActive then
            giveTpTool();tpLed.BackgroundColor3=Color3.fromRGB(125,211,252)
            tpStateTxt.Text="tool in backpack";tpStateTxt.TextColor3=Color3.fromRGB(125,211,252)
            tpALt.Text="remove tp tool";TweenService:Create(knobDot,TweenInfo.new(.2),{Position=UDim2.new(0,14,0.5,-5),BackgroundColor3=Color3.fromRGB(125,211,252)}):Play()
            TweenService:Create(tpAS,TweenInfo.new(.2),{Transparency=0.6,Color=Color3.fromRGB(125,211,252)}):Play()
            setStatus("tp tool → given",Color3.fromRGB(125,211,252))
        else
            removeTpTool();tpLed.BackgroundColor3=Color3.fromRGB(30,41,59)
            tpStateTxt.Text="tool not equipped";tpStateTxt.TextColor3=Color3.fromRGB(51,65,85)
            tpALt.Text="give tp tool";TweenService:Create(knobDot,TweenInfo.new(.2),{Position=UDim2.new(0,2,0.5,-5),BackgroundColor3=Color3.fromRGB(71,85,105)}):Play()
            TweenService:Create(tpAS,TweenInfo.new(.2),{Transparency=0.94,Color=Color3.fromRGB(255,255,255)}):Play()
            setStatus("tp tool → removed",Color3.fromRGB(248,113,113))
        end
    end)
end

-- FUCK FACE PANEL
do
    local p=newPanel("bobber");local sf,_=newScroll(p)
    makeLabel(sf,"FUCK FACE SETTINGS — PRESS Z TO TOGGLE",1)
    local sg=Instance.new("Frame",sf);sg.Size=UDim2.new(1,0,0,1);sg.BackgroundTransparency=1;sg.AutomaticSize=Enum.AutomaticSize.Y;sg.LayoutOrder=2;sg.BorderSizePixel=0
    local sgl=Instance.new("UIGridLayout",sg);sgl.CellPadding=UDim2.new(0,10,0,10);sgl.CellSize=UDim2.new(0.5,-10,0,80);sgl.SortOrder=Enum.SortOrder.LayoutOrder

    local function makeSettingBox(parent,lbl,order,opts,defaultIdx,onChange)
        local box=Instance.new("Frame",parent);box.Size=UDim2.new(1,0,1,0);box.BackgroundColor3=Color3.fromRGB(255,255,255);box.BackgroundTransparency=0.97;box.BorderSizePixel=0;box.LayoutOrder=order
        newCorner(10,box);newStroke(Color3.fromRGB(255,255,255),0.94,1,box);newPad(12,12,12,12,box)
        local bl=Instance.new("UIListLayout",box);bl.SortOrder=Enum.SortOrder.LayoutOrder;bl.Padding=UDim.new(0,7)
        -- FIX: removed .Letter property — just set text normally
        local tl2=Instance.new("TextLabel",box);tl2.Size=UDim2.new(1,0,0,12);tl2.BackgroundTransparency=1;tl2.Text=lbl;tl2.Font=Enum.Font.Code;tl2.TextSize=8;tl2.TextColor3=Color3.fromRGB(51,65,85);tl2.TextXAlignment=Enum.TextXAlignment.Left;tl2.LayoutOrder=1

        local ddwF=Instance.new("Frame",box);ddwF.Size=UDim2.new(1,0,0,30);ddwF.BackgroundTransparency=1;ddwF.LayoutOrder=2
        local bg2=Instance.new("Frame",ddwF);bg2.Size=UDim2.new(1,0,0,30);bg2.BackgroundColor3=Color3.fromRGB(255,255,255);bg2.BackgroundTransparency=0.96;bg2.BorderSizePixel=0;newCorner(7,bg2);newStroke(Color3.fromRGB(255,255,255),0.91,1,bg2)
        local vl2=Instance.new("TextLabel",bg2);vl2.Size=UDim2.new(1,-20,1,0);vl2.Position=UDim2.new(0,9,0,0);vl2.BackgroundTransparency=1;vl2.Text=opts[defaultIdx][2];vl2.Font=Enum.Font.Code;vl2.TextSize=10;vl2.TextColor3=Color3.fromRGB(226,232,240);vl2.TextXAlignment=Enum.TextXAlignment.Left
        local cl2=Instance.new("TextLabel",bg2);cl2.Size=UDim2.new(0,12,1,0);cl2.Position=UDim2.new(1,-14,0,0);cl2.BackgroundTransparency=1;cl2.Text="▾";cl2.Font=Enum.Font.Code;cl2.TextSize=9;cl2.TextColor3=Color3.fromRGB(51,65,85)

        local dropF2=Instance.new("Frame",gui);dropF2.BackgroundColor3=Color3.fromRGB(10,10,20);dropF2.BackgroundTransparency=0.04;dropF2.BorderSizePixel=0;dropF2.ZIndex=20;dropF2.Visible=false;dropF2.Size=UDim2.new(0,1,0,1);newCorner(8,dropF2);newStroke(Color3.fromRGB(255,255,255),0.88,1,dropF2)
        local dList2=Instance.new("UIListLayout",dropF2);dList2.SortOrder=Enum.SortOrder.LayoutOrder
        local items2={}
        for idx2,opt in ipairs(opts) do
            local item2=Instance.new("TextButton",dropF2);item2.Size=UDim2.new(1,0,0,28);item2.BackgroundColor3=Color3.fromRGB(255,255,255);item2.BackgroundTransparency=1;item2.BorderSizePixel=0;item2.Text=opt[2];item2.Font=Enum.Font.Code;item2.TextSize=10;item2.TextColor3=idx2==defaultIdx and Color3.fromRGB(52,211,153) or Color3.fromRGB(100,116,139);item2.TextXAlignment=Enum.TextXAlignment.Left;item2.ZIndex=21;item2.LayoutOrder=idx2
            local ip2=Instance.new("UIPadding",item2);ip2.PaddingLeft=UDim.new(0,10)
            item2.MouseEnter:Connect(function() item2.BackgroundTransparency=0.92 end)
            item2.MouseLeave:Connect(function() item2.BackgroundTransparency=1 end)
            item2.MouseButton1Click:Connect(function()
                vl2.Text=opt[2]
                for _,it3 in ipairs(items2) do it3.TextColor3=Color3.fromRGB(100,116,139) end
                item2.TextColor3=Color3.fromRGB(52,211,153);dropF2.Visible=false;onChange(opt[1])
                setStatus(string.lower(lbl).." → "..tostring(opt[1]),Color3.fromRGB(52,211,153))
            end)
            table.insert(items2,item2)
        end
        local isDOpen2=false
        local trig2=Instance.new("TextButton",bg2);trig2.Size=UDim2.new(1,0,1,0);trig2.BackgroundTransparency=1;trig2.Text="";trig2.ZIndex=5
        trig2.MouseButton1Click:Connect(function()
            isDOpen2=not isDOpen2
            if isDOpen2 then
                local abs2=bg2.AbsolutePosition;local sz2=bg2.AbsoluteSize
                dropF2.Size=UDim2.new(0,sz2.X,0,#opts*28+4);dropF2.Position=UDim2.new(0,abs2.X,0,abs2.Y+sz2.Y+2);dropF2.Visible=true
            else dropF2.Visible=false end
        end)
    end

    makeSettingBox(sg,"SPEED",1,{{10,"10 — slow"},{20,"20 — default"},{35,"35 — fast"},{60,"60 — rapid"},{100,"100 — insane"}},2,function(val) bobSpeed=val end)
    makeSettingBox(sg,"RANGE",2,{{0.3,"0.3 — tight"},{0.6,"0.6 — default"},{1.0,"1.0 — wide"},{1.8,"1.8 — extreme"},{3.0,"3.0 — chaos"}},2,function(val) bobRange=val end)
end

-- ANIMS PANEL
do
    local p=newPanel("anims");local sf,_=newScroll(p)
    local searchBox=Instance.new("TextBox",sf);searchBox.Size=UDim2.new(1,0,0,32);searchBox.BackgroundColor3=Color3.fromRGB(255,255,255);searchBox.BackgroundTransparency=0.96;searchBox.BorderSizePixel=0;searchBox.LayoutOrder=1;searchBox.PlaceholderText="search animations...";searchBox.PlaceholderColor3=Color3.fromRGB(30,41,59);searchBox.Text="";searchBox.Font=Enum.Font.Code;searchBox.TextSize=10;searchBox.TextColor3=Color3.fromRGB(226,232,240);searchBox.ClearTextOnFocus=false;newCorner(8,searchBox);newStroke(Color3.fromRGB(255,255,255),0.91,1,searchBox)
    local sbPad=Instance.new("UIPadding",searchBox);sbPad.PaddingLeft=UDim.new(0,10)

    local stopRow=Instance.new("Frame",sf);stopRow.Size=UDim2.new(1,0,0,26);stopRow.BackgroundTransparency=1;stopRow.LayoutOrder=2
    local stopBtn=Instance.new("TextButton",stopRow);stopBtn.Size=UDim2.new(0,72,1,0);stopBtn.BackgroundColor3=Color3.fromRGB(248,113,113);stopBtn.BackgroundTransparency=0.88;stopBtn.BorderSizePixel=0;stopBtn.Text="stop all";stopBtn.Font=Enum.Font.Code;stopBtn.TextSize=9;stopBtn.TextColor3=Color3.fromRGB(248,113,113);newCorner(6,stopBtn);newStroke(Color3.fromRGB(248,113,113),0.8,1,stopBtn)
    local nowPL=Instance.new("TextLabel",stopRow);nowPL.Size=UDim2.new(1,-80,1,0);nowPL.Position=UDim2.new(0,78,0,0);nowPL.BackgroundTransparency=1;nowPL.Text="playing: none";nowPL.Font=Enum.Font.Code;nowPL.TextSize=9;nowPL.TextColor3=Color3.fromRGB(30,41,59);nowPL.TextXAlignment=Enum.TextXAlignment.Left

    local animSF=Instance.new("ScrollingFrame",sf);animSF.Size=UDim2.new(1,0,0,230);animSF.CanvasSize=UDim2.new(0,0,0,0);animSF.ScrollBarThickness=3;animSF.ScrollBarImageColor3=Color3.fromRGB(255,255,255);animSF.ScrollBarImageTransparency=0.88;animSF.BackgroundTransparency=1;animSF.BorderSizePixel=0;animSF.LayoutOrder=3
    local animGrid=Instance.new("UIGridLayout",animSF);animGrid.CellPadding=UDim2.new(0,5,0,5);animGrid.CellSize=UDim2.new(0,100,0,44);animGrid.SortOrder=Enum.SortOrder.LayoutOrder
    animGrid:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function() animSF.CanvasSize=UDim2.new(0,0,0,animGrid.AbsoluteContentSize.Y) end)

    local allBtns={}
    for _,anim in ipairs(animations) do
        local ab=Instance.new("TextButton",animSF);ab.Size=UDim2.new(1,0,1,0);ab.BackgroundColor3=Color3.fromRGB(255,255,255);ab.BackgroundTransparency=0.97;ab.BorderSizePixel=0;ab.Text=anim.name;ab.Font=Enum.Font.Code;ab.TextSize=9;ab.TextWrapped=true;ab.TextColor3=Color3.fromRGB(71,85,105);newCorner(7,ab);newStroke(Color3.fromRGB(255,255,255),0.94,1,ab)
        ab.MouseEnter:Connect(function() TweenService:Create(ab,TweenInfo.new(.13),{BackgroundTransparency=.92}):Play();ab.TextColor3=Color3.fromRGB(226,232,240) end)
        ab.MouseLeave:Connect(function() if not ab:GetAttribute("playing") then TweenService:Create(ab,TweenInfo.new(.13),{BackgroundTransparency=.97}):Play();ab.TextColor3=Color3.fromRGB(71,85,105) end end)
        ab.MouseButton1Click:Connect(function()
            clik()
            for _,tr in pairs(activeTracks) do if tr then pcall(function() tr:Stop() end) end end
            activeTracks={}
            for _,b2 in ipairs(allBtns) do b2:SetAttribute("playing",false);TweenService:Create(b2,TweenInfo.new(.13),{BackgroundTransparency=.97}):Play();b2.TextColor3=Color3.fromRGB(71,85,105) end
            ab:SetAttribute("playing",true);TweenService:Create(ab,TweenInfo.new(.13),{BackgroundTransparency=.88}):Play();ab.TextColor3=Color3.fromRGB(251,191,36)
            nowPL.Text="playing: "..anim.name:gsub("\n"," ")
            setStatus("playing: "..anim.name:gsub("\n"," "),Color3.fromRGB(251,191,36))
            if player.Character then
                local humanoid=player.Character:FindFirstChildOfClass("Humanoid")
                if humanoid then
                    local an2=Instance.new("Animation");an2.AnimationId="rbxassetid://"..anim.id
                    local track=humanoid:LoadAnimation(an2);track:Play();track.Looped=anim.looped;track.TimePosition=anim.timepos;track:AdjustSpeed(anim.speed);track:AdjustWeight(999)
                    activeTracks[anim.id]=track
                    if anim.freeze then track.Stopped:Once(function() if humanoid and humanoid.Parent then humanoid.AutoRotate=false;humanoid.WalkSpeed=0;humanoid.JumpPower=0 end end) end
                end
            end
        end)
        table.insert(allBtns,ab)
    end

    searchBox:GetPropertyChangedSignal("Text"):Connect(function()
        local q=string.lower(searchBox.Text)
        for _,ab in ipairs(allBtns) do ab.Visible=q=="" or string.find(string.lower(ab.Text),q,1,true)~=nil end
        animGrid:GetPropertyChangedSignal("AbsoluteContentSize"):Wait()
        animSF.CanvasSize=UDim2.new(0,0,0,animGrid.AbsoluteContentSize.Y)
    end)
    stopBtn.MouseButton1Click:Connect(function()
        clik()
        for _,tr in pairs(activeTracks) do if tr then pcall(function() tr:Stop() end) end end
        activeTracks={}
        for _,ab in ipairs(allBtns) do ab:SetAttribute("playing",false);TweenService:Create(ab,TweenInfo.new(.13),{BackgroundTransparency=.97}):Play();ab.TextColor3=Color3.fromRGB(71,85,105) end
        nowPL.Text="playing: none";setStatus("stopped all",Color3.fromRGB(248,113,113))
    end)
end

switchTab("actions")

-----------------------------------------------------------------------
-- FPS COUNTER
-----------------------------------------------------------------------
local fpsFrames, fpsLast = 0, tick()
RunService.Heartbeat:Connect(function()
    fpsFrames += 1
    local now = tick()
    if now - fpsLast >= 0.5 then
        local fps = math.round(fpsFrames / (now - fpsLast))
        fpsFrames = 0; fpsLast = now
        local str = fps.." fps"
        fpsTxt.Text = str; pFpsTxt.Text = str
        local col = fps >= 55 and Color3.fromRGB(52,211,153) or fps >= 30 and Color3.fromRGB(251,191,36) or Color3.fromRGB(248,113,113)
        fpsTxt.TextColor3 = col; fpsDot.BackgroundColor3 = col
    end
end)

-----------------------------------------------------------------------
-- CLOSE / MIN / REOPEN
-----------------------------------------------------------------------
local function showPill()
    pillGui.Enabled=true
    TweenService:Create(frame,TweenInfo.new(.2,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Size=UDim2.new(0,FW,0,0),BackgroundTransparency=1}):Play()
    task.delay(.2,function() gui.Enabled=false end)
end
local function hidePill()
    gui.Enabled=true;frame.Size=UDim2.new(0,FW,0,0);frame.BackgroundTransparency=1
    TweenService:Create(frame,TweenInfo.new(.3,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Size=UDim2.new(0,FW,0,FH),BackgroundTransparency=0.06}):Play()
    pillGui.Enabled=false
end
closeBtn.MouseButton1Click:Connect(function() clik();showPill() end)
minBtn.MouseButton1Click:Connect(function() clik();showPill() end)
pReopen.MouseButton1Click:Connect(function() clik();hidePill() end)

-----------------------------------------------------------------------
-- DRAG
-----------------------------------------------------------------------
local dragging,dragStart,startPos
frame.InputBegan:Connect(function(inp)
    if inp.UserInputType==Enum.UserInputType.MouseButton1 then dragging=true;dragStart=inp.Position;startPos=frame.Position end
end)
UIS.InputChanged:Connect(function(inp)
    if dragging and inp.UserInputType==Enum.UserInputType.MouseMovement then
        local d=inp.Position-dragStart
        frame.Position=UDim2.new(startPos.X.Scale,startPos.X.Offset+d.X,startPos.Y.Scale,startPos.Y.Offset+d.Y)
    end
end)
UIS.InputEnded:Connect(function(inp)
    if inp.UserInputType==Enum.UserInputType.MouseButton1 then dragging=false end
end)

-----------------------------------------------------------------------
-- LAUNCH — auto-run both scripts then show hub
-----------------------------------------------------------------------
task.spawn(function()
    pcall(function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/temphubb-hub/systembroken/refs/heads/main/sbroken"))()
    end)
end)

task.spawn(function()
    pcall(function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source"))()
    end)
end)

task.spawn(function()
    runLoader(function()
        gui.Enabled = true
        switchTab("actions")
    end)
end)
