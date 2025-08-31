-- LocalScript em StarterPlayerScripts
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- Configurações
local settings = {
    AIM_PART = nil,
    FOV_ENABLED = true,
    FOV_RADIUS = 150,
    FOV_COLOR = Color3.fromRGB(0,255,0),
    FOV_DYNAMIC = true,
    TEAM_CHECK = false,
    WALL_CHECK = false,
    KILL_CHECK = true,
    ESP_BOX = false,
    ESP_LINE = false,
    ESP_SKELETON = false,
    ESP_COLOR = Color3.fromRGB(255,0,0),
    ESP_DYNAMIC = true,
    AUTO_REVISTAR = false,
    REVISTAR_KEY = Enum.KeyCode.T
}

-- Variável para alvo do aimbot
local closestTarget = nil

-- FOV
local FovCircle = Drawing.new("Circle")
FovCircle.Thickness = 2
FovCircle.Filled = false
FovCircle.Radius = settings.FOV_RADIUS
FovCircle.Color = settings.FOV_COLOR
FovCircle.Visible = settings.FOV_ENABLED

-- Função cor dinâmica
local function getDynamicColor()
    return Color3.fromHSV(tick()%5/5,1,1)
end

-- GUI principal
local gui = Instance.new("ScreenGui", LocalPlayer:WaitForChild("PlayerGui"))
gui.Name = "SigmasHub"

local mainFrame = Instance.new("Frame", gui)
mainFrame.Size = UDim2.new(0,500,0,500)
mainFrame.Position = UDim2.new(0.25,-500,0.2,0)
mainFrame.BackgroundColor3 = Color3.fromRGB(30,30,30)
Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0,12)
mainFrame.Active = true
mainFrame.Draggable = true

-- Título
local title = Instance.new("TextLabel", mainFrame)
title.Size = UDim2.new(1,0,0,40)
title.BackgroundColor3 = Color3.fromRGB(20,20,20)
title.Text = "🌟 Sigmas Hub 🌟"
title.TextColor3 = Color3.fromRGB(0,255,150)
title.Font = Enum.Font.SourceSansBold
title.TextSize = 20

-- Botão minimizar
local minimizeBtn = Instance.new("TextButton", mainFrame)
minimizeBtn.Size = UDim2.new(0,35,0,35)
minimizeBtn.Position = UDim2.new(1,-40,0,5)
minimizeBtn.Text = "-"
minimizeBtn.TextColor3 = Color3.fromRGB(255,255,255)
minimizeBtn.BackgroundColor3 = Color3.fromRGB(50,50,50)
Instance.new("UICorner", minimizeBtn).CornerRadius = UDim.new(0,6)

local contentFrame = Instance.new("Frame", mainFrame)
contentFrame.Size = UDim2.new(1,-10,1,-80)
contentFrame.Position = UDim2.new(0,5,0,75)
contentFrame.BackgroundTransparency = 1

local minimized = false
minimizeBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    contentFrame.Visible = not minimized
    minimizeBtn.Text = minimized and "+" or "-"
end)

-- Animação de entrada
TweenService:Create(mainFrame,TweenInfo.new(0.5,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Position=UDim2.new(0.25,0,0.2,0)}):Play()

-- Abas
local tabs = {}
local function createTabButton(name,xPos,tabFrame)
    local btn = Instance.new("TextButton", mainFrame)
    btn.Size = UDim2.new(0,120,0,30)
    btn.Position = UDim2.new(0,xPos,0,45)
    btn.Text = name
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 16
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.BackgroundColor3 = Color3.fromRGB(50,50,50)
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0,6)
    btn.MouseButton1Click:Connect(function()
        for _,f in pairs(tabs) do f.Visible = false end
        tabFrame.Visible = true
    end)
    return btn
end

local aimbotFrame = Instance.new("Frame", contentFrame)
aimbotFrame.Size = UDim2.new(1,0,1,0)
aimbotFrame.BackgroundTransparency = 1
aimbotFrame.Visible = true

local espFrame = Instance.new("Frame", contentFrame)
espFrame.Size = UDim2.new(1,0,1,0)
espFrame.BackgroundTransparency = 1
espFrame.Visible = false

local configFrame = Instance.new("Frame", contentFrame)
configFrame.Size = UDim2.new(1,0,1,0)
configFrame.BackgroundTransparency = 1
configFrame.Visible = false

local miscFrame = Instance.new("Frame", contentFrame)
miscFrame.Size = UDim2.new(1,0,1,0)
miscFrame.BackgroundTransparency = 1
miscFrame.Visible = false

tabs = {aimbotFrame,espFrame,configFrame,miscFrame}
createTabButton("Aimbot",10,aimbotFrame)
createTabButton("ESP",140,espFrame)
createTabButton("Configurações",270,configFrame)
createTabButton("Misc",400,miscFrame)

-- Função para criar botão
local function createButton(parent,text,callback,y)
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(0.9,0,0,30)
    btn.Position = UDim2.new(0.05,0,0,y)
    btn.BackgroundColor3 = Color3.fromRGB(50,50,50)
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 16
    btn.Text = text
    btn.MouseButton1Click:Connect(function() callback(btn) end)
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0,8)
    return y+40
end

-- Construção Aimbot
local y = 10
y = createButton(aimbotFrame,"Focar Cabeça",function() settings.AIM_PART="Head" end,y)
y = createButton(aimbotFrame,"Focar Peito",function() settings.AIM_PART="Torso" end,y)
y = createButton(aimbotFrame,"Desligar Foco",function() settings.AIM_PART=nil end,y)
y = createButton(aimbotFrame,"FOV: On/Off",function() settings.FOV_ENABLED = not settings.FOV_ENABLED end,y)

-- Construção ESP
local y2 = 10
y2 = createButton(espFrame,"ESP Caixa: Off",function(btn) settings.ESP_BOX = not settings.ESP_BOX btn.Text="ESP Caixa: "..(settings.ESP_BOX and "On" or "Off") end,y2)
y2 = createButton(espFrame,"ESP Linha: Off",function(btn) settings.ESP_LINE = not settings.ESP_LINE btn.Text="ESP Linha: "..(settings.ESP_LINE and "On" or "Off") end,y2)
y2 = createButton(espFrame,"ESP Skeleton: Off",function(btn) settings.ESP_SKELETON = not settings.ESP_SKELETON btn.Text="ESP Skeleton: "..(settings.ESP_SKELETON and "On" or "Off") end,y2)

-- Construção Configurações
local y3 = 10
y3 = createButton(configFrame,"Team Check: Off",function(btn) settings.TEAM_CHECK = not settings.TEAM_CHECK btn.Text="Team Check: "..(settings.TEAM_CHECK and "On" or "Off") end,y3)
y3 = createButton(configFrame,"Wall Check: Off",function(btn) settings.WALL_CHECK = not settings.WALL_CHECK btn.Text="Wall Check: "..(settings.WALL_CHECK and "On" or "Off") end,y3)
y3 = createButton(configFrame,"Kill Check: On/Off",function(btn) settings.KILL_CHECK = not settings.KILL_CHECK end,y3)

-- Construção Misc
local y4 = 10
y4 = createButton(miscFrame,"Auto Revistar: Off",function(btn)
    settings.AUTO_REVISTAR = not settings.AUTO_REVISTAR
    btn.Text="Auto Revistar: "..(settings.AUTO_REVISTAR and "On" or "Off")
end,y4)

-- Atalhos do Aimbot (T/Y/P)
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.UserInputType == Enum.UserInputType.Keyboard then
        if input.KeyCode == Enum.KeyCode.T then
            settings.AIM_PART = "Head"
        elseif input.KeyCode == Enum.KeyCode.Y then
            settings.AIM_PART = "Torso"
        elseif input.KeyCode == Enum.KeyCode.P then
            settings.AIM_PART = nil
        end
        -- Auto Revistar
        if settings.AUTO_REVISTAR and input.KeyCode == settings.REVISTAR_KEY then
            local ChatEvent = game:GetService("ReplicatedStorage"):WaitForChild("DefaultChatSystemChatEvents"):WaitForChild("SayMessageRequest")
            ChatEvent:FireServer("/revistar","All")
        end
    end
end)

-- Loop principal (Aimbot + ESP + FOV)
RunService.RenderStepped:Connect(function()
    -- FOV
    FovCircle.Position = Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y/2)
    FovCircle.Radius = settings.FOV_RADIUS
    FovCircle.Color = settings.FOV_DYNAMIC and getDynamicColor() or settings.FOV_COLOR
    FovCircle.Visible = settings.FOV_ENABLED

    -- Aimbot
    if settings.AIM_PART then
        local center = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
        local shortestDist = math.huge
        closestTarget = nil
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(settings.AIM_PART) then
                if settings.TEAM_CHECK and player.Team == LocalPlayer.Team then continue end
                if settings.KILL_CHECK and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health <= 0 then continue end
                if settings.WALL_CHECK and player.Character:FindFirstChild("HumanoidRootPart") and workspace:Raycast(Camera.CFrame.Position,(player.Character.HumanoidRootPart.Position-Camera.CFrame.Position).Unit*300,{LocalPlayer.Character}) then continue end
                local pos,_ = Camera:WorldToViewportPoint(player.Character[settings.AIM_PART].Position)
                local dist = (Vector2.new(pos.X,pos.Y)-center).Magnitude
                if settings.FOV_ENABLED and dist>settings.FOV_RADIUS then continue end
                if dist<shortestDist then
                    shortestDist = dist
                    closestTarget = player.Character[settings.AIM_PART]
                end
            end
        end
        if closestTarget and closestTarget.Parent then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, closestTarget.Position)
        end
    end

    -- ESP
    for _,player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            if settings.TEAM_CHECK and player.Team == LocalPlayer.Team then continue end
            if settings.KILL_CHECK and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health <= 0 then continue end
            local root = player.Character.HumanoidRootPart
            local pos,onScreen = Camera:WorldToViewportPoint(root.Position)
            if not onScreen then continue end
            local screenPos = Vector2.new(pos.X,pos.Y)
            local color = settings.ESP_DYNAMIC and getDynamicColor() or settings.ESP_COLOR

            local function drawLine(from,to)
                if from and to then
                    local l = Drawing.new("Line")
                    l.From = from
                    l.To = to
                    l.Color = color
                    l.Thickness = 1
                    task.delay(0.03,function() l:Remove() end)
                end
            end

            local function drawBox(center,size)
                local tl = center + Vector2.new(-size.X/2,-size.Y/2)
                local tr = center + Vector2.new(size.X/2,-size.Y/2)
                local bl = center + Vector2.new(-size.X/2,size.Y/2)
                local br = center + Vector2.new(size.X/2,size.Y/2)
                drawLine(tl,tr) drawLine(tr,br) drawLine(br,bl) drawLine(bl,tl)
            end

            if settings.ESP_BOX then drawBox(screenPos,Vector2.new(50,100)) end
            if settings.ESP_LINE then drawLine(Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y),screenPos) end
            if settings.ESP_SKELETON then
                local parts = {"Head","Torso","LeftArm","RightArm","LeftLeg","RightLeg"}
                local posTable = {}
                for _,p in pairs(parts) do
                    local obj = player.Character:FindFirstChild(p)
                    if obj then
                        local sp,vis = Camera:WorldToViewportPoint(obj.Position)
                        if vis then posTable[p] = Vector2.new(sp.X,sp.Y) end
                    end
                end
                drawLine(posTable.Head,posTable.Torso)
                drawLine(posTable.Torso,posTable.LeftArm)
                drawLine(posTable.Torso,posTable.RightArm)
                drawLine(posTable.Torso,posTable.LeftLeg)
                drawLine(posTable.Torso,posTable.RightLeg)
            end
        end
    end
end)
