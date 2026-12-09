-- 🛡️ VERSIÓN FINAL: SIT SIEMPRE + CAMINAR + GUI AMARILLO PASTEL + BLOQUEO DE CÁMARA ARREGLADO
-- ✅ .Sit = TRUE SIEMPRE | ✅ Movimiento libre | ✅ Bloqueo de cámara funciona perfecto
-- ✅ GUI deslizable pequeña | ✅ Colores amarillo pastel

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Enabled = false
local Conexiones = {}
local EstadosOriginales = {}

-- 🎨 GUI PEQUEÑA Y DESLIZABLE - AMARILLO PASTEL
local Gui = Instance.new("ScreenGui")
Gui.Name = "SitProtector"
Gui.Parent = LocalPlayer:WaitForChild("PlayerGui")
Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Gui.ResetOnSpawn = false

local Marco = Instance.new("Frame")
Marco.Size = UDim2.new(0, 120, 0, 55)
Marco.Position = UDim2.new(0.02, 0, 0.02, 0)
Marco.BackgroundColor3 = Color3.fromRGB(250, 235, 170)  -- Amarillo pastel claro
Marco.BorderColor3 = Color3.fromRGB(245, 210, 90)     -- Borde amarillo
Marco.BorderSizePixel = 2
Marco.Active = true
Marco.Draggable = true
Marco.Parent = Gui

local Boton = Instance.new("TextButton")
Boton.Size = UDim2.new(0, 90, 0, 35)
Boton.Position = UDim2.new(0.5, -45, 0.5, -17)
Boton.BackgroundColor3 = Color3.fromRGB(245, 210, 90)  -- Amarillo pastel
Boton.TextColor3 = Color3.fromRGB(70, 60, 40)          -- Texto marrón oscuro
Boton.Font = Enum.Font.GothamBold
Boton.TextSize = 12
Boton.Text = "OFF"
Boton.AutoLocalize = false
Boton.Parent = Marco

-- 📋 GUARDAR ESTADOS ORIGINALES
local function GuardarEstadosOriginales(Personaje)
    if not Personaje then return end
    local Hum = Personaje:FindFirstChildWhichIsA("Humanoid")
    if not Hum then return end
    EstadosOriginales = {
        Sit = false,
        PlatformStand = false,
        AutoRotate = true,
        Seated = Hum:GetStateEnabled(Enum.HumanoidStateType.Seated),
        FallingDown = Hum:GetStateEnabled(Enum.HumanoidStateType.FallingDown),
        Ragdoll = Hum:GetStateEnabled(Enum.HumanoidStateType.Ragdoll),
        PlatformStanding = Hum:GetStateEnabled(Enum.HumanoidStateType.PlatformStanding),
    }
end

-- 🔄 RESTAURAR TODO A LA NORMALIDAD
local function RestaurarTodoNormal()
    local Pj = LocalPlayer.Character
    if not Pj then return end
    local Hum = Pj:FindFirstChildWhichIsA("Humanoid")
    local Raiz = Pj:FindFirstChild("HumanoidRootPart")
    if not Hum then return end

    Hum.Sit = EstadosOriginales.Sit
    Hum.PlatformStand = EstadosOriginales.PlatformStand
    Hum.AutoRotate = EstadosOriginales.AutoRotate
    Hum:SetStateEnabled(Enum.HumanoidStateType.Seated, EstadosOriginales.Seated)
    Hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, EstadosOriginales.FallingDown)
    Hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, EstadosOriginales.Ragdoll)
    Hum:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, EstadosOriginales.PlatformStanding)
end

-- 🧠 LÓGICA PRINCIPAL
local function CambiarEstado()
    Enabled = not Enabled

    if Enabled then
        Boton.Text = "ON"
        Boton.BackgroundColor3 = Color3.fromRGB(170, 245, 180)  -- Verde pastel al activar
        GuardarEstadosOriginales(LocalPlayer.Character)

        Conexiones.Bucle = RunService.Heartbeat:Connect(function()
            local Pj = LocalPlayer.Character
            if not Pj then return end
            local Hum = Pj:FindFirstChildWhichIsA("Humanoid")
            local Raiz = Pj:FindFirstChild("HumanoidRootPart")
            if not Hum or not Raiz then return end

            -- ✅ SIT = TRUE SIEMPRE
            Hum.Sit = true
            Hum:SetStateEnabled(Enum.HumanoidStateType.Seated, false)
            Hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
            Hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
            Hum:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, false)
            Hum.AutoRotate = true
            Hum.PlatformStand = false

            -- ✅ Anti-empuje SIN bloquear la cámara
            if math.abs(Raiz.RotVelocity.Y) > 8 then
                Raiz.RotVelocity = Vector3.new(0, math.sign(Raiz.RotVelocity.Y) * 8, 0)
            end

            -- 🛡️ Anti-abrazo
            for _, Pieza in Pj:GetChildren() do
                if Pieza:IsA("Weld") or Pieza:IsA("WeldConstraint") or Pieza:IsA("Motor6D") then
                    if Pieza.Name ~= "RootJoint" and Pieza.Name ~= "Neck" and Pieza.Name ~= "Waist"
                    and not Pieza:FindFirstAncestorWhichIsA("Tool") then
                        Pieza:Destroy()
                    end
                end
            end
        end)
    else
        Boton.Text = "OFF"
        Boton.BackgroundColor3 = Color3.fromRGB(245, 210, 90)  -- Volver a amarillo
        if Conexiones.Bucle then
            Conexiones.Bucle:Disconnect()
            Conexiones.Bucle = nil
        end
        RestaurarTodoNormal()
    end
end

-- 🖱️ ACTIVAR / DESACTIVAR
Boton.MouseButton1Click:Connect(CambiarEstado)

-- 🔄 REAPARECER AL RESPAWNEAR
LocalPlayer.CharacterAdded:Connect(function()
    task.wait(0.2)
    Gui.Parent = LocalPlayer:WaitForChild("PlayerGui")
    if Enabled then
        Enabled = false
        CambiarEstado()
    end
end)