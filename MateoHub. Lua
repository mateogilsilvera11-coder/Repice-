
-- MATEO HUB V1.0
-- Interfaz movil para Roblox

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "MateoHub"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local purple = Color3.fromRGB(145,65,220)
local dark = Color3.fromRGB(22,17,30)

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(260,330)
main.Position = UDim2.new(.5,-130,.5,-165)
main.BackgroundColor3 = dark
main.Parent = gui
Instance.new("UICorner",main).CornerRadius = UDim.new(0,12)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,45)
title.BackgroundColor3 = purple
title.Text = "MATEO HUB"
title.TextColor3 = Color3.new(1,1,1)
title.TextSize = 22
title.Font = Enum.Font.GothamBold
title.Parent = main

local function button(name,y,callback)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(.85,0,0,38)
    b.Position = UDim2.new(.075,0,0,y)
    b.BackgroundColor3 = Color3.fromRGB(55,35,75)
    b.TextColor3 = Color3.new(1,1,1)
    b.Text = name
    b.Parent = main
    b.Font = Enum.Font.GothamBold
    Instance.new("UICorner",b).CornerRadius = UDim.new(0,8)
    b.Activated:Connect(callback)
    return b
end

local open = Instance.new("TextButton")
open.Size = UDim2.fromOffset(60,60)
open.Position = UDim2.new(0,20,.5,0)
open.BackgroundColor3 = purple
open.Text = "MH"
open.TextColor3 = Color3.new(1,1,1)
open.Parent = gui
Instance.new("UICorner",open).CornerRadius = UDim.new(1,0)

open.Activated:Connect(function()
    main.Visible = not main.Visible
end)

local fov = Instance.new("Frame")
fov.Size = UDim2.fromOffset(150,150)
fov.AnchorPoint = Vector2.new(.5,.5)
fov.Position = UDim2.fromScale(.5,.5)
fov.BackgroundTransparency = 1
fov.Visible = false
fov.Parent = gui

Instance.new("UICorner",fov).CornerRadius = UDim.new(1,0)
local stroke = Instance.new("UIStroke",fov)
stroke.Color = purple
stroke.Thickness = 2

local fovOn = false
button("FOV: OFF",60,function()
    fovOn = not fovOn
    fov.Visible = fovOn
end)

local cross = Instance.new("TextLabel")
cross.Size = UDim2.fromOffset(40,40)
cross.AnchorPoint = Vector2.new(.5,.5)
cross.Position = UDim2.fromScale(.5,.5)
cross.BackgroundTransparency = 1
cross.Text = "+"
cross.TextColor3 = purple
cross.TextSize = 30
cross.Parent = gui

button("CROSSHAIR",110,function()
    cross.Visible = not cross.Visible
end)

button("TEAM: RED / BLUE",160,function()
    print("Selector visual de equipos")
end)

button("FPS BOOST",210,function()
    print("Configuracion visual")
end)

button("CERRAR",260,function()
    main.Visible = false
end)

print("MATEO HUB iniciado")
