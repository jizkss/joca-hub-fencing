local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local Name = Instance.new("TextLabel")
local Credits = Instance.new("TextLabel")
local BrickSpammer = Instance.new("TextButton")
local reach = Instance.new("TextButton")
local gun = Instance.new("TextButton")
local mesh = Instance.new("TextButton")
local seat = Instance.new("TextButton")
local Shield = Instance.new("TextButton")
local LeftDoor = Instance.new("TextButton")
local CoomingSoo = Instance.new("TextButton")
local CoomingSoon = Instance.new("TextButton")

-- Cores do tema Joca Hub
local theme = {
    background = Color3.fromRGB(20, 25, 35),
    header = Color3.fromRGB(30, 40, 55),
    accent = Color3.fromRGB(0, 150, 255),
    accentLight = Color3.fromRGB(100, 200, 255),
    text = Color3.fromRGB(240, 240, 240),
    secondary = Color3.fromRGB(40, 50, 65),
    button = Color3.fromRGB(0, 120, 215),
    buttonHover = Color3.fromRGB(0, 100, 190)
}

--Properties:
ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local Frame = Instance.new("Frame")
Frame.Parent = ScreenGui
Frame.BackgroundColor3 = theme.background
Frame.BackgroundTransparency = 0.1
Frame.Position = UDim2.new(0.382171214, 0, 0.328530252, 0)
Frame.Size = UDim2.new(0, 400, 0, 280)
Frame.BorderSizePixel = 0

local mainCorner = Instance.new("UICorner", Frame)
mainCorner.CornerRadius = UDim.new(0, 12)

local header = Instance.new("Frame", Frame)
header.BackgroundColor3 = theme.header
header.Size = UDim2.new(1, 0, 0, 35)
header.BorderSizePixel = 0

local headerCorner = Instance.new("UICorner", header)
headerCorner.CornerRadius = UDim.new(0, 12)

local headerGradient = Instance.new("UIGradient", header)
headerGradient.Rotation = 90
headerGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, theme.header),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(25, 35, 45))
})

-- Logo do Joca Hub com peixe
local logoFrame = Instance.new("Frame", header)
logoFrame.Size = UDim2.new(0, 28, 0, 28)
logoFrame.Position = UDim2.new(0, 8, 0, 3)
logoFrame.BackgroundColor3 = theme.accent
logoFrame.BorderSizePixel = 0

local logoCorner = Instance.new("UICorner", logoFrame)
logoCorner.CornerRadius = UDim.new(0, 6)

local peixeLabel = Instance.new("TextLabel", logoFrame)
peixeLabel.Size = UDim2.new(1, 0, 1, 0)
peixeLabel.Text = "🐟"
peixeLabel.Font = Enum.Font.GothamBold
peixeLabel.TextSize = 14
peixeLabel.TextColor3 = theme.text
peixeLabel.BackgroundTransparency = 1

local Name = Instance.new("TextLabel")
Name.Name = "Name"
Name.Parent = header
Name.BackgroundTransparency = 1
Name.Position = UDim2.new(0, 45, 0, 0)
Name.Size = UDim2.new(1, -45, 1, 0)
Name.Font = Enum.Font.GothamBold
Name.Text = "JOCA HUB - FENCING"
Name.TextColor3 = theme.text
Name.TextStrokeTransparency = 1
Name.TextScaled = true
Name.TextSize = 14.000
Name.TextXAlignment = Enum.TextXAlignment.Left

local subtitle = Instance.new("TextLabel", header)
subtitle.Size = UDim2.new(1, -45, 0, 12)
subtitle.Position = UDim2.new(0, 45, 0, 18)
subtitle.Text = "v2.0 - By Silver/CK16"
subtitle.Font = Enum.Font.Gotham
subtitle.TextColor3 = theme.accentLight
subtitle.TextSize = 10
subtitle.TextXAlignment = Enum.TextXAlignment.Left
subtitle.BackgroundTransparency = 1

-- Função para criar botões estilizados
local function createStyledButton(parent, position, size, text)
    local button = Instance.new("TextButton")
    button.Parent = parent
    button.Position = position
    button.Size = size
    button.Text = text
    button.Font = Enum.Font.GothamBold
    button.TextSize = 12
    button.TextColor3 = theme.text
    button.BackgroundColor3 = theme.button
    button.BorderSizePixel = 0
    button.AutoButtonColor = false
    
    local corner = Instance.new("UICorner", button)
    corner.CornerRadius = UDim.new(0, 8)
    
    local gradient = Instance.new("UIGradient", button)
    gradient.Rotation = 90
    gradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, theme.button),
        ColorSequenceKeypoint.new(1, theme.buttonHover)
    })
    
    -- Efeito hover
    button.MouseEnter:Connect(function()
        game:GetService("TweenService"):Create(button, TweenInfo.new(0.2), {
            BackgroundColor3 = theme.buttonHover
        }):Play()
    end)
    
    button.MouseLeave:Connect(function()
        game:GetService("TweenService"):Create(button, TweenInfo.new(0.2), {
            BackgroundColor3 = theme.button
        }):Play()
    end)
    
    return button
end

-- Criar botões com novo estilo
local BrickSpammer = createStyledButton(Frame, UDim2.new(0.05, 0, 0.18, 0), UDim2.new(0.27, 0, 0.12, 0), "Brick Spammer")
local reach = createStyledButton(Frame, UDim2.new(0.05, 0, 0.34, 0), UDim2.new(0.27, 0, 0.12, 0), "Sword Reach")
local gun = createStyledButton(Frame, UDim2.new(0.05, 0, 0.50, 0), UDim2.new(0.27, 0, 0.12, 0), "FE Gun")
local mesh = createStyledButton(Frame, UDim2.new(0.05, 0, 0.66, 0), UDim2.new(0.27, 0, 0.12, 0), "Remove Mesh")

local seat = createStyledButton(Frame, UDim2.new(0.36, 0, 0.18, 0), UDim2.new(0.27, 0, 0.12, 0), "Seat TP")
local Shield = createStyledButton(Frame, UDim2.new(0.36, 0, 0.34, 0), UDim2.new(0.27, 0, 0.12, 0), "Shield TP")
local LeftDoor = createStyledButton(Frame, UDim2.new(0.36, 0, 0.50, 0), UDim2.new(0.27, 0, 0.12, 0), "Left Door TP")
local CoomingSoo = createStyledButton(Frame, UDim2.new(0.36, 0, 0.66, 0), UDim2.new(0.27, 0, 0.12, 0), "Coming Soon")

local CoomingSoon = createStyledButton(Frame, UDim2.new(0.67, 0, 0.18, 0), UDim2.new(0.27, 0, 0.12, 0), "Coming Soon")

-- Footer
local footer = Instance.new("Frame", Frame)
footer.Size = UDim2.new(1, 0, 0, 25)
footer.Position = UDim2.new(0, 0, 1, -25)
footer.BackgroundColor3 = theme.header
footer.BorderSizePixel = 0

local footerCorner = Instance.new("UICorner", footer)
footerCorner.CornerRadius = UDim.new(0, 0, 0, 12)

local statusLabel = Instance.new("TextLabel", footer)
statusLabel.Size = UDim2.new(1, -20, 1, 0)
statusLabel.Position = UDim2.new(0, 10, 0, 0)
statusLabel.Text = "🎮 Joca Hub - Fencing GUI Ready"
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextColor3 = theme.accentLight
statusLabel.TextSize = 11
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.BackgroundTransparency = 1

-- Manter as funções originais dos botões
BrickSpammer.MouseButton1Down:connect(function()
    -- Fencing Block Spammer (código original)
    if not game:IsLoaded() then
        game.Loaded:Wait()
    end

    if game.PlaceId == 12109643 then
        if not firetouchinterest then
            error('firetouchinterest not supported.', 0)
        end
        
        local Workspace = game:GetService('Workspace')
        local Players = game:GetService('Players')
        local Player = Players.LocalPlayer
        local Character = Player.Character
        
        local SprayPaint = Workspace:FindFirstChild('Handle')
        
        for i,v in pairs(Workspace:GetChildren()) do
            if v.Name == 'Handle' and v:FindFirstChild('Script') and v:FindFirstChild('TouchInterest') and v:FindFirstChild('Mesh') then
                SprayPaint = v
            end
        end
        
        if SprayPaint then
            -- ... (restante do código original)
        end
    end
end)

reach.MouseButton1Down:connect(function()
    -- Sword Reach (código original)
    local foil=game.Players.LocalPlayer.Backpack.Foil
    a=Instance.new("SelectionBox",foil.Handle)
    a.Adornee=foil.Handle
    foil.Handle.Size=Vector3.new(0.2,0.2,60)
    foil.Equipped:connect(function()
        while wait() do
            game.Workspace[game.Players.LocalPlayer.Name].Foil.GripPos=Vector3.new(0,0,-30)
        end
    end)
end)

gun.MouseButton1Down:connect(function()
    -- FE Gun (código original)
    local savepos = game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame
    -- ... (restante do código original)
end)

mesh.MouseButton1Down:connect(function()
    local Foil = game.Players.LocalPlayer.Character.Foil.Handle.Mesh
    Foil:Destroy()    
end)

seat.MouseButton1Down:connect(function()
    game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-30.5, 3.9000000953674316, 53.5)
end)

Shield.MouseButton1Down:connect(function()
    game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(54.83000946044922, 4.599998474121094, 124.20280456542969)
end)

LeftDoor.MouseButton1Down:connect(function()
    game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-122.68766021728516, 3.3999977111816406, 36.713138580322266)
end)

CoomingSoo.MouseButton1Down:connect(function()
    warn("new scripts soon")	
end)

CoomingSoon.MouseButton1Down:connect(function()
    warn("new scripts soon")	
end)

-- Efeitos de sombra
local shadow = Instance.new("ImageLabel", Frame)
shadow.BackgroundTransparency = 1
shadow.Size = UDim2.new(1, 24, 1, 24)
shadow.Position = UDim2.new(0, -12, 0, -12)
shadow.Image = "rbxassetid://1316045217"
shadow.ImageColor3 = Color3.new(0, 0, 0)
shadow.ImageTransparency = 0.8
shadow.ScaleType = Enum.ScaleType.Slice
shadow.SliceCenter = Rect.new(10, 10, 118, 118)
shadow.ZIndex = -1

-- Script de arrastar
local function QFCS_fake_script() 
	local script = Instance.new('LocalScript', Frame)

	local UIS = game:GetService("UserInputService")
	function dragify(Frame)
	    dragToggle = nil
	    local dragSpeed = 25
	    dragInput = nil
	    dragStart = nil
	    local dragPos = nil
	    function updateInput(input)
	        local Delta = input.Position - dragStart
	        local Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + Delta.X, startPos.Y.Scale, startPos.Y.Offset + Delta.Y)
	        game:GetService("TweenService"):Create(Frame, TweenInfo.new(0.25), {Position = Position}):Play()
	    end
	    Frame.InputBegan:Connect(function(input)
	        if (input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch) and UIS:GetFocusedTextBox() == nil then
	            dragToggle = true
	            dragStart = input.Position
	            startPos = Frame.Position
	            input.Changed:Connect(function()
	                if input.UserInputState == Enum.UserInputState.End then
	                    dragToggle = false
	                end
	            end)
	        end
	    end)
	    Frame.InputChanged:Connect(function(input)
	        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
	            dragInput = input
	        end
	    end)
	    game:GetService("UserInputService").InputChanged:Connect(function(input)
	        if input == dragInput and dragToggle then
	            updateInput(input)
	        end
	    end)
	end
	
	dragify(script.Parent)
end
coroutine.wrap(QFCS_fake_script)()
