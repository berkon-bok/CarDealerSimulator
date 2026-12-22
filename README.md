# CarDealerSimulator
-- CAR DEALER SIMULATOR 2.0
-- MAIN SERVER SCRIPT

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")

local START_MONEY = 11000

-- НАСТРОЙКИ МАШИН

local Cars = {
    {Name="Hatchback", Price=3000, Sell=4000, Color=Color3.fromRGB(180,180,180)},
    {Name="Sedan", Price=6500, Sell=8000, Color=Color3.fromRGB(30,100,220)},
    {Name="Sport Coupe", Price=10000, Sell=12500, Color=Color3.fromRGB(210,30,30)},
}

local Inventories = {}

-- ГРАФИКА

Lighting.Technology = Enum.Technology.Future
Lighting.GlobalShadows = true
Lighting.Brightness = 3
Lighting.ClockTime = 14
Lighting.EnvironmentSpecularScale = 1

local atmosphere = Instance.new("Atmosphere")
atmosphere.Density = 0.2
atmosphere.Haze = 1
atmosphere.Parent = Lighting

local bloom = Instance.new("BloomEffect")
bloom.Intensity = 0.25
bloom.Size = 24
bloom.Parent = Lighting

local colorCorrection = Instance.new("ColorCorrectionEffect")
colorCorrection.Contrast = 0.15
colorCorrection.Saturation = 0.12
colorCorrection.Parent = Lighting

-- СОЗДАНИЕ МИРА

local old = Workspace:FindFirstChild("CarDealerWorld")
if old then old:Destroy() end

local World = Instance.new("Folder")
World.Name = "CarDealerWorld"
World.Parent = Workspace

local function Part(name,size,pos,color,material)
    local p = Instance.new("Part")
    p.Name = name
    p.Size = size
    p.Position = pos
    p.Anchored = true
    p.Color = color
    p.Material = material or Enum.Material.SmoothPlastic
    p.TopSurface = Enum.SurfaceType.Smooth
    p.BottomSurface = Enum.SurfaceType.Smooth
    p.Parent = World
    return p
end

-- ПЛОЩАДКА

Part("ShowroomFloor",
    Vector3.new(140,1,120),
    Vector3.new(0,-0.5,0),
    Color3.fromRGB(75,75,80),
    Enum.Material.Concrete)

-- СТЕНЫ

Part("BackWall",
    Vector3.new(140,22,2),
    Vector3.new(0,11,-59),
    Color3.fromRGB(25,28,35))

Part("LeftWall",
    Vector3.new(2,22,120),
    Vector3.new(-69,11,0),
    Color3.fromRGB(25,28,35))

Part("RightWall",
    Vector3.new(2,22,120),
    Vector3.new(69,11,0),
    Color3.fromRGB(25,28,35))

-- КРЫША

Part("Roof",
    Vector3.new(140,2,120),
    Vector3.new(0,23,0),
    Color3.fromRGB(35,38,45))

-- СТЕКЛЯННЫЙ ФАСАД

local glass = Part("FrontGlass",
    Vector3.new(125,17,0.5),
    Vector3.new(0,9,59),
    Color3.fromRGB(100,190,230),
    Enum.Material.Glass)

glass.Transparency = 0.65
glass.CanCollide = false

-- ВЫВЕСКА

local sign = Part("Sign",
    Vector3.new(55,9,1),
    Vector3.new(0,15,-57),
    Color3.fromRGB(15,100,220),
    Enum.Material.Neon)

local gui = Instance.new("SurfaceGui")
gui.Face = Enum.NormalId.Front
gui.Parent = sign

local title = Instance.new("TextLabel")
title.Size = UDim2.fromScale(1,1)
title.BackgroundTransparency = 1
title.Text = "CAR DEALERSHIP"
title.TextScaled = true
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.GothamBlack
title.Parent = gui

-- МАШИНЫ

local function CreateCar(car, position, display)

    local model = Instance.new("Model")
    model.Name = car.Name
    model.Parent = World

    local body = Instance.new("Part")
    body.Name = "Body"
    body.Size = Vector3.new(8,2,13)
    body.Position = position + Vector3.new(0,2,0)
    body.Anchored = true
    body.Color = car.Color
    body.Material = Enum.Material.Metal
    body.Parent = model

    local roof = Instance.new("Part")
    roof.Name = "Roof"
    roof.Size = Vector3.new(6,2,6)
    roof.Position = position + Vector3.new(0,4,0)
    roof.Anchored = true
    roof.Color = Color3.fromRGB(30,35,45)
    roof.Material = Enum.Material.Glass
    roof.Transparency = 0.25
    roof.Parent = model

    -- КОЛЁСА

    for _,x in ipairs({-4,4}) do
        for _,z in ipairs({-4,4}) do
            local wheel = Instance.new("Part")
            wheel.Name = "Wheel"
            wheel.Shape = Enum.PartType.Cylinder
            wheel.Size = Vector3.new(1.5,1.5,1.5)
            wheel.Position = position + Vector3.new(x,1,z)
            wheel.Orientation = Vector3.new(0,0,90)
            wheel.Anchored = true
            wheel.Color = Color3.fromRGB(15,15,15)
            wheel.Material = Enum.Material.Rubber
            wheel.Parent = model
        end
    end

    -- ФАРЫ

    for _,x in ipairs({-2.7,2.7}) do
        local light = Part("Headlight",
            Vector3.new(1.5,0.5,0.2),
            position + Vector3.new(x,2.5,6.6),
            Color3.fromRGB(255,255,220),
            Enum.Material.Neon)
        light.Parent = model
    end

    model.PrimaryPart = body

    -- КНОПКА ПОКУПКИ

    if display then
        local prompt = Instance.new("ProximityPrompt")
        prompt.ActionText = "Купить за "..car.Price.."$"
        prompt.ObjectText = car.Name
        prompt.KeyboardKeyCode = Enum.KeyCode.E
        prompt.HoldDuration = 1
        prompt.MaxActivationDistance = 12
        prompt.Parent = body

        prompt.Triggered:Connect(function(player)

            local stats = player:FindFirstChild("leaderstats")
            local money = stats and stats:FindFirstChild("Money")

            if not money then return end

            if money.Value < car.Price then
                print("Недостаточно денег!")
                return
            end

            money.Value -= car.Price

            table.insert(Inventories[player.UserId], {
                Name = car.Name,
                Sell = car.Sell
            })

            print(player.Name.." купил "..car.Name)
            print("Остаток: "..money.Value)
        end)
    end

    return model
end

-- ВЫСТАВКА МАШИН

for i,car in ipairs(Cars) do

    local x = (i-2)*35

    CreateCar(car,Vector3.new(x,0,-15),true)

    Part("DisplayPad",
        Vector3.new(22,0.3,25),
        Vector3.new(x,0.1,-15),
        Color3.fromRGB(35,40,50),
        Enum.Material.Metal)
end

-- ТЕРМИНАЛ ПРОДАЖИ

local terminal = Part("SellTerminal",
    Vector3.new(8,6,4),
    Vector3.new(0,3,35),
    Color3.fromRGB(20,120,220),
    Enum.Material.Metal)

local sellPrompt = Instance.new("ProximityPrompt")
sellPrompt.ActionText = "Продать первую машину"
sellPrompt.ObjectText = "Автосалон"
sellPrompt.KeyboardKeyCode = Enum.KeyCode.E
sellPrompt.HoldDuration = 1
sellPrompt.Parent = terminal

sellPrompt.Triggered:Connect(function(player)

    local inventory = Inventories[player.UserId]
    if not inventory or #inventory == 0 then
        print("У тебя нет автомобилей!")
        return
    end

    local car = table.remove(inventory,1)
    player.leaderstats.Money.Value += car.Sell

    print("Продан автомобиль "..car.Name)
end)

-- РАБОТНИКИ: ДЕКОРАТИВНЫЕ NPC

local function CreateWorker(position)

    local model = Instance.new("Model")
    model.Name = "DealershipWorker"
    model.Parent = World

    local function bodyPart(name,size,offset,color)
        local p = Instance.new("Part")
        p.Name = name
        p.Size = size
        p.Position = position + offset
        p.Anchored = true
        p.Color = color
        p.Parent = model
        return p
    end

    bodyPart("Body",Vector3.new(2,3,1),
        Vector3.new(0,3,0),
        Color3.fromRGB(20,60,150))

    local head = bodyPart("Head",Vector3.new(1.5,1.5,1.5),
        Vector3.new(0,5.2,0),
        Color3.fromRGB(230,180,140))

    local nameGui = Instance.new("BillboardGui")
    nameGui.Size = UDim2.fromOffset(150,35)
    nameGui.StudsOffset = Vector3.new(0,2,0)
    nameGui.AlwaysOnTop = true
    nameGui.Parent = head

    local textLabel = Instance.new("TextLabel")
    textLabel.Size = UDim2.fromScale(1,1)
    textLabel.BackgroundTransparency = 1
    textLabel.Text = "ПРОДАВЕЦ"
    textLabel.TextScaled = true
    textLabel.TextColor3 = Color3.new(1,1,1)
    textLabel.Parent = nameGui
end

CreateWorker(Vector3.new(-55,0,25))
CreateWorker(Vector3.new(55,0,25))

-- ИГРОКИ И ДЕНЬГИ

Players.PlayerAdded:Connect(function(player)

    Inventories[player.UserId] = {}

    local stats = Instance.new("Folder")
    stats.Name = "leaderstats"
    stats.Parent = player

    local money = Instance.new("IntValue")
    money.Name = "Money"
    money.Value = START_MONEY
    money.Parent = stats
end)

Players.PlayerRemoving:Connect(function(player)
    Inventories[player.UserId] = nil
end)

print("CAR DEALER SIMULATOR 2.0 LOADED!")
