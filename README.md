-- =============================================
-- GUI APARTE: TPWalk Bypass Combinado v2
-- TPWalk + Shift Lock + SIT SIEMPRE (modulo nuevo)
-- =============================================

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local Character = Player.Character or Player.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local HumanoidRootPart = Character:WaitForChild("HumanoidRootPart")

-- ESTADO
local TPWalkEnabled = false
local Velocidad_TPWalk = 0.30
local BotonFlotante_Visible = true

-- Declaraciones adelantadas (la GUI las usa en SetCombinado)
local BtnCombinado, BtnFlotante

-- ============================================================
-- MÓDULO SIT SIEMPRE (reemplaza autsit=true)
-- .Sit = TRUE SIEMPRE | Movimiento libre | Cámara OK
-- ============================================================
local SitEnabled = false
local SitConexiones = {}
local SitEstadosOriginales = {}

local function GuardarEstadosOriginales(Personaje)
    if not Personaje then return end
    local Hum = Personaje:FindFirstChildWhichIsA("Humanoid")
    if not Hum then return end
    SitEstadosOriginales = {
        Sit = false,
        PlatformStand = false,
        AutoRotate = true,
        Seated = Hum:GetStateEnabled(Enum.HumanoidStateType.Seated),
        FallingDown = Hum:GetStateEnabled(Enum.HumanoidStateType.FallingDown),
        Ragdoll = Hum:GetStateEnabled(Enum.HumanoidStateType.Ragdoll),
        PlatformStanding = Hum:GetStateEnabled(Enum.HumanoidStateType.PlatformStanding),
    }
end

local function RestaurarTodoNormal()
    local Pj = Player.Character
    if not Pj then return end
    local Hum = Pj:FindFirstChildWhichIsA("Humanoid")
    if not Hum then return end
    Hum.Sit = SitEstadosOriginales.Sit
    Hum.PlatformStand = SitEstadosOriginales.PlatformStand
    Hum.AutoRotate = SitEstadosOriginales.AutoRotate
    Hum:SetStateEnabled(Enum.HumanoidStateType.Seated, SitEstadosOriginales.Seated)
    Hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, SitEstadosOriginales.FallingDown)
    Hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, SitEstadosOriginales.Ragdoll)
    Hum:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, SitEstadosOriginales.PlatformStanding)
end

local function SetSitSiempre(s)
    SitEnabled = s
    if s then
        GuardarEstadosOriginales(Player.Character)
        if not SitConexiones.Bucle then
            SitConexiones.Bucle = RunService.Heartbeat:Connect(function()
                local Pj = Player.Character
                if not Pj then return end
                local Hum = Pj:FindFirstChildWhichIsA("Humanoid")
                local Raiz = Pj:FindFirstChild("HumanoidRootPart")
                if not Hum or not Raiz then return end

                -- SIT = TRUE SIEMPRE
                Hum.Sit = true
                Hum:SetStateEnabled(Enum.HumanoidStateType.Seated, false)
                Hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
                Hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
                Hum:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, false)
                Hum.AutoRotate = true
                Hum.PlatformStand = false

                -- Anti-empuje SIN bloquear la cámara
                if math.abs(Raiz.RotVelocity.Y) > 8 then
                    Raiz.RotVelocity = Vector3.new(0, math.sign(Raiz.RotVelocity.Y) * 8, 0)
                end

                -- Anti-abrazo
                for _, Pieza in Pj:GetChildren() do
                    if Pieza:IsA("Weld") or Pieza:IsA("WeldConstraint") or Pieza:IsA("Motor6D") then
                        if Pieza.Name ~= "RootJoint" and Pieza.Name ~= "Neck" and Pieza.Name ~= "Waist"
                        and not Pieza:FindFirstAncestorWhichIsA("Tool") then
                            Pieza:Destroy()
                        end
                    end
                end
            end)
        end
    else
        if SitConexiones.Bucle then
            SitConexiones.Bucle:Disconnect()
            SitConexiones.Bucle = nil
        end
        RestaurarTodoNormal()
    end
end

-- Al reaparecer, re-aplicar el Sit Siempre
Player.CharacterAdded:Connect(function()
    task.wait(0.2)
    if SitEnabled then
        GuardarEstadosOriginales(Player.Character)
    end
end)

-- ============================================================
-- MÓDULO TPWALK (movimiento; el Sit lo maneja el módulo nuevo)
-- ============================================================
local TPWalkConn = nil
local function SetTPWalk(s)
    TPWalkEnabled = s
    if s then
        if not TPWalkConn then
            TPWalkConn = RunService.RenderStepped:Connect(function()
                if not TPWalkEnabled then return end
                local ch = Player.Character
                if not ch then return end
                local hum = ch:FindFirstChildOfClass("Humanoid")
                local hrp = ch:FindFirstChild("HumanoidRootPart")
                if not hum or not hrp then return end
                if hum.MoveDirection.Magnitude > 0.1 then
                    local speedMultiplier = Velocidad_TPWalk * 55
                    hrp.AssemblyLinearVelocity = Vector3.new(
                        hum.MoveDirection.X * speedMultiplier,
                        hrp.AssemblyLinearVelocity.Y,
                        hum.MoveDirection.Z * speedMultiplier
                    )
                end
            end)
        end
    else
        if TPWalkConn then TPWalkConn:Disconnect(); TPWalkConn = nil end
    end
end

-- ============================================================
-- MÓDULO SHIFT LOCK (bloqueo de cámara)
-- ============================================================
local ShiftLockConn = nil
local function SetShiftLock(s)
    if s then
        if not ShiftLockConn then
            ShiftLockConn = RunService.RenderStepped:Connect(function()
                UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter
            end)
        end
    else
        if ShiftLockConn then ShiftLockConn:Disconnect(); ShiftLockConn = nil end
        UserInputService.MouseBehavior = Enum.MouseBehavior.Default
    end
end

-- ============================================================
-- BOTÓN COMBINADO (los 3 juntos)
-- ============================================================
local function SetCombinado(s)
    SetTPWalk(s)
    SetShiftLock(s)
    SetSitSiempre(s)
    if s then
        BtnCombinado.BackgroundColor3 = Color3.fromRGB(0, 180, 90)
        BtnCombinado.Text = "BYPASS ACTIVO ✓"
        BtnFlotante.BackgroundColor3 = Color3.fromRGB(0, 180, 90)
        BtnFlotante.Text = "TPW ✓"
    else
        BtnCombinado.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
        BtnCombinado.Text = "ACTIVAR BYPASS COMPLETO"
        BtnFlotante.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
        BtnFlotante.Text = "TPW"
    end
end

-- ============================================================
-- GUI PRINCIPAL
-- ============================================================
local Gui = Instance.new("ScreenGui")
Gui.Name = "TPWalk_Bypass"
Gui.ResetOnSpawn = false
Gui.Parent = Player:WaitForChild("PlayerGui")

local Marco = Instance.new("Frame")
Marco.Name = "Marco"
Marco.Size = UDim2.new(0, 260, 0, 220)
Marco.Position = UDim2.new(0, 30, 0, 30)
Marco.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Marco.BorderColor3 = Color3.fromRGB(60, 60, 60)
Marco.BorderSizePixel = 2
Marco.Active = true
Marco.Draggable = true
Marco.Parent = Gui

local Titulo = Instance.new("TextLabel")
Titulo.Size = UDim2.new(1, 0, 0, 35)
Titulo.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
Titulo.Font = Enum.Font.GothamBold
Titulo.Text = "TPWALK BYPASS v2"
Titulo.TextColor3 = Color3.fromRGB(255, 255, 255)
Titulo.TextSize = 14
Titulo.Parent = Marco

-- BOTÓN PRINCIPAL (LOS 3 JUNTOS)
BtnCombinado = Instance.new("TextButton")
BtnCombinado.Name = "BtnCombinado"
BtnCombinado.Size = UDim2.new(0, 220, 0, 40)
BtnCombinado.Position = UDim2.new(0, 20, 0, 50)
BtnCombinado.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
BtnCombinado.Font = Enum.Font.GothamBold
BtnCombinado.Text = "ACTIVAR BYPASS COMPLETO"
BtnCombinado.TextColor3 = Color3.fromRGB(255, 255, 255)
BtnCombinado.TextSize = 12
BtnCombinado.Parent = Marco

-- SLIDER VELOCIDAD
local EtiquetaVel = Instance.new("TextLabel")
EtiquetaVel.Size = UDim2.new(0, 220, 0, 25)
EtiquetaVel.Position = UDim2.new(0, 20, 0, 110)
EtiquetaVel.BackgroundTransparency = 1
EtiquetaVel.Font = Enum.Font.Gotham
EtiquetaVel.Text = "VELOCIDAD: 0.30"
EtiquetaVel.TextColor3 = Color3.fromRGB(200, 200, 200)
EtiquetaVel.TextSize = 11
EtiquetaVel.Parent = Marco

local SliderMarco = Instance.new("Frame")
SliderMarco.Size = UDim2.new(0, 220, 0, 15)
SliderMarco.Position = UDim2.new(0, 20, 0, 140)
SliderMarco.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
SliderMarco.Parent = Marco

local SliderRelleno = Instance.new("Frame")
SliderRelleno.Size = UDim2.new(0, 66, 1, 0)
SliderRelleno.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
SliderRelleno.Parent = SliderMarco

-- TOGGLE BOTÓN FLOTANTE
local BtnMostrarFlotante = Instance.new("TextButton")
BtnMostrarFlotante.Size = UDim2.new(0, 220, 0, 30)
BtnMostrarFlotante.Position = UDim2.new(0, 20, 0, 175)
BtnMostrarFlotante.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
BtnMostrarFlotante.Font = Enum.Font.Gotham
BtnMostrarFlotante.Text = "MOSTRAR BOTÓN FLOTANTE"
BtnMostrarFlotante.TextColor3 = Color3.fromRGB(255, 255, 255)
BtnMostrarFlotante.TextSize = 10
BtnMostrarFlotante.Parent = Marco

-- BOTÓN FLOTANTE ARRASTRABLE
BtnFlotante = Instance.new("TextButton")
BtnFlotante.Name = "BtnFlotante"
BtnFlotante.Size = UDim2.new(0, 55, 0, 55)
BtnFlotante.Position = UDim2.new(0, 320, 0, 80)
BtnFlotante.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
BtnFlotante.Font = Enum.Font.GothamBold
BtnFlotante.Text = "TPW"
BtnFlotante.TextColor3 = Color3.fromRGB(255, 255, 255)
BtnFlotante.TextSize = 14
BtnFlotante.Active = true
BtnFlotante.Draggable = true
BtnFlotante.Parent = Gui

-- EVENTOS
BtnCombinado.MouseButton1Click:Connect(function()
    SetCombinado(not TPWalkEnabled)
end)
BtnFlotante.MouseButton1Click:Connect(function()
    SetCombinado(not TPWalkEnabled)
end)

BtnMostrarFlotante.MouseButton1Click:Connect(function()
    BotonFlotante_Visible = not BotonFlotante_Visible
    BtnFlotante.Visible = BotonFlotante_Visible
end)

-- SLIDER (mouse + touch)
local ArrastrandoSlider = false
SliderMarco.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        ArrastrandoSlider = true
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if ArrastrandoSlider and (input.UserInputType == Enum.UserInputType.MouseMovement
    or input.UserInputType == Enum.UserInputType.Touch) then
        local PosX = math.clamp(input.Position.X - SliderMarco.AbsolutePosition.X, 0, SliderMarco.AbsoluteSize.X)
        SliderRelleno.Size = UDim2.new(0, PosX, 1, 0)
        Velocidad_TPWalk = math.clamp(PosX / SliderMarco.AbsoluteSize.X * 20, 0.01, 20)
        EtiquetaVel.Text = "VELOCIDAD: " .. string.format("%.2f", Velocidad_TPWalk)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        ArrastrandoSlider = false
    end
end)

-- RECARGAR REFERENCIAS AL RESPAWN
Player.CharacterAdded:Connect(function(NuevoChar)
    Character = NuevoChar
    Humanoid = Character:WaitForChild("Humanoid")
    HumanoidRootPart = Character:WaitForChild("HumanoidRootPart")
end)
