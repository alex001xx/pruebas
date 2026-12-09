-- ============================================================
-- 🚀 TPWALK (BYPASS) — GUI APARTE [Standalone]
-- ============================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

local TPWalkEnabled, TPWalkSpeed, TPWalkConn = false, 0.30, nil

-- TPWALK NUEVO (Anti-Rubberband + Shift Lock + Joystick OK) — CÓDIGO ORIGINAL EXACTO
getgenv().TPWalkEnabled = false
getgenv().TPWalkSpeed = TPWalkSpeed
local function SetTPWalk(s)
    TPWalkEnabled = s
    getgenv().TPWalkEnabled = s
    if s then
        if not TPWalkConn then
            TPWalkConn = RunService.RenderStepped:Connect(function()
                if not getgenv().TPWalkEnabled then return end

                local character = LocalPlayer.Character
                if not character then return end

                local humanoid = character:FindFirstChildOfClass("Humanoid")
                local hrp = character:FindFirstChild("HumanoidRootPart")
                local camera = workspace.CurrentCamera

                if not humanoid or not hrp or not camera then return end

                -- Anti-Rubberband
                humanoid.Sit = true
                humanoid:SetStateEnabled(Enum.HumanoidStateType.Seated, false)
                humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
                humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
                humanoid:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, false)
                humanoid.PlatformStand = false

                -- Detectar Shift Lock
                local shiftLockActivo = (UserInputService.MouseBehavior == Enum.MouseBehavior.LockCenter)

                if shiftLockActivo then
                    humanoid.AutoRotate = false
                    local camLook = camera.CFrame.LookVector
                    local targetY = math.atan2(-camLook.X, -camLook.Z)
                    hrp.CFrame = CFrame.new(hrp.Position) * CFrame.Angles(0, targetY, 0)
                else
                    humanoid.AutoRotate = true
                end

                if humanoid.MoveDirection.Magnitude > 0.1 then
                    local speedMultiplier = getgenv().TPWalkSpeed * 55
                    hrp.AssemblyLinearVelocity = Vector3.new(
                        humanoid.MoveDirection.X * speedMultiplier,
                        hrp.AssemblyLinearVelocity.Y,
                        humanoid.MoveDirection.Z * speedMultiplier
                    )
                end
            end)
        end
    else
        if TPWalkConn then TPWalkConn:Disconnect(); TPWalkConn = nil end
        pcall(function()
            local character = LocalPlayer.Character
            if character then
                local humanoid = character:FindFirstChildOfClass("Humanoid")
                if humanoid then
                    humanoid.Sit = false
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.Seated, true)
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, true)
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, true)
                    humanoid.AutoRotate = true
                end
            end
        end)
    end
end

-- ============================================================
-- 🖼️ GUI APARTE
-- ============================================================
local gui = Instance.new("ScreenGui")
gui.Name = "TPWalkStandalone"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local puesto = pcall(function()
    if gethui then gui.Parent = gethui() else gui.Parent = game:GetService("CoreGui") end
end)
if not puesto then pcall(function() gui.Parent = LocalPlayer:WaitForChild("PlayerGui") end) end

-- Marco principal
local Marco = Instance.new("Frame")
Marco.Name = "TPWalkPanel"
Marco.Size = UDim2.new(0, 220, 0, 130)
Marco.Position = UDim2.new(0.5, -110, 0.4, 0)
Marco.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
Marco.BorderSizePixel = 0
Marco.Active = true
Marco.Draggable = true
Marco.Parent = gui
Instance.new("UICorner", Marco).CornerRadius = UDim.new(0, 12)
local BordeMarco = Instance.new("UIStroke")
BordeMarco.Thickness = 2
BordeMarco.Color = Color3.fromRGB(60, 190, 100)
BordeMarco.Parent = Marco

-- Título
local Titulo = Instance.new("TextLabel")
Titulo.Size = UDim2.new(1, -20, 0, 28)
Titulo.Position = UDim2.new(0, 10, 0, 6)
Titulo.BackgroundTransparency = 1
Titulo.Font = Enum.Font.GothamBold
Titulo.Text = "🚀 TPWalk (Bypass)"
Titulo.TextColor3 = Color3.fromRGB(255, 255, 255)
Titulo.TextSize = 15
Titulo.TextXAlignment = Enum.TextXAlignment.Left
Titulo.Parent = Marco

-- Botón ON/OFF
local Boton = Instance.new("TextButton")
Boton.Size = UDim2.new(1, -20, 0, 36)
Boton.Position = UDim2.new(0, 10, 0, 38)
Boton.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
Boton.Font = Enum.Font.GothamBold
Boton.Text = "OFF"
Boton.TextColor3 = Color3.fromRGB(255, 255, 255)
Boton.TextSize = 15
Boton.BorderSizePixel = 0
Boton.AutoLocalize = false
Boton.Parent = Marco
Instance.new("UICorner", Boton).CornerRadius = UDim.new(0, 8)
local BordeBoton = Instance.new("UIStroke")
BordeBoton.Thickness = 2
BordeBoton.Color = Color3.fromRGB(60, 190, 100)
BordeBoton.Parent = Boton

-- Label del slider
local VelLabel = Instance.new("TextLabel")
VelLabel.Size = UDim2.new(1, -20, 0, 16)
VelLabel.Position = UDim2.new(0, 10, 0, 78)
VelLabel.BackgroundTransparency = 1
VelLabel.Font = Enum.Font.Gotham
VelLabel.Text = "Velocidad: " .. tostring(TPWalkSpeed)
VelLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
VelLabel.TextSize = 12
VelLabel.TextXAlignment = Enum.TextXAlignment.Left
VelLabel.Parent = Marco

-- Slider
local SliderBG = Instance.new("Frame")
SliderBG.Size = UDim2.new(1, -20, 0, 12)
SliderBG.Position = UDim2.new(0, 10, 0, 102)
SliderBG.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
SliderBG.BorderSizePixel = 0
SliderBG.Parent = Marco
Instance.new("UICorner", SliderBG).CornerRadius = UDim.new(1, 0)

local SliderFill = Instance.new("Frame")
SliderFill.Size = UDim2.new(0, 0, 1, 0)
SliderFill.BackgroundColor3 = Color3.fromRGB(60, 190, 100)
SliderFill.BorderSizePixel = 0
SliderFill.Parent = SliderBG
Instance.new("UICorner", SliderFill).CornerRadius = UDim.new(1, 0)

local Knob = Instance.new("Frame")
Knob.Size = UDim2.new(0, 16, 0, 16)
Knob.Position = UDim2.new(0, -8, 0.5, -8)
Knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
Knob.BorderSizePixel = 0
Knob.Parent = SliderBG
Instance.new("UICorner", Knob).CornerRadius = UDim.new(1, 0)

local MIN_V, MAX_V = 0.01, 20
local arrastrandoSlider = false

local function AplicarSlider(frac)
    frac = math.clamp(frac, 0, 1)
    TPWalkSpeed = math.floor((MIN_V + (MAX_V - MIN_V) * frac) * 100 + 0.5) / 100
    getgenv().TPWalkSpeed = TPWalkSpeed
    SliderFill.Size = UDim2.new(frac, 0, 1, 0)
    Knob.Position = UDim2.new(frac, -8, 0.5, -8)
    VelLabel.Text = "Velocidad: " .. tostring(TPWalkSpeed)
end
AplicarSlider((TPWalkSpeed - MIN_V) / (MAX_V - MIN_V))

local function ActualizarBoton()
    if TPWalkEnabled then
        Boton.Text = "ON ✓"
        Boton.BackgroundColor3 = Color3.fromRGB(60, 190, 100)
        BordeBoton.Color = Color3.fromRGB(255, 255, 255)
    else
        Boton.Text = "OFF"
        Boton.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
        BordeBoton.Color = Color3.fromRGB(60, 190, 100)
    end
end
ActualizarBoton()

Boton.MouseButton1Click:Connect(function()
    SetTPWalk(not TPWalkEnabled)
    ActualizarBoton()
end)

-- Arrastre del slider (mouse y táctil)
local function PosicionSlider(inputX)
    local absPos = SliderBG.AbsolutePosition.X
    local absSize = SliderBG.AbsoluteSize.X
    local frac = (inputX - absPos) / absSize
    AplicarSlider(frac)
end

SliderBG.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        arrastrandoSlider = true
        PosicionSlider(input.Position.X)
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if arrastrandoSlider and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        PosicionSlider(input.Position.X)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        arrastrandoSlider = false
    end
end)
