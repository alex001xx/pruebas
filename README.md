-- ==================================================
-- 📋 AA.toki | v39 (fix: TP -500 solo al tocar el botón flotante visible)
-- ==================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local StarterGui = game:GetService("StarterGui")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local COLOR_TEXTO = Color3.fromRGB(230, 230, 230)
local COLOR_BARRA = Color3.fromRGB(35, 35, 35)
local TRANSPARENCIA_BARRA = 0.35

local BTN_AQUA_ACTIVA = Color3.fromRGB(120, 240, 210)
local COLOR_CAFE = Color3.fromRGB(75, 48, 22)
local COLOR_BORDE = Color3.fromRGB(255, 255, 255)

local COLOR_FONDO_LISTA = Color3.fromRGB(25, 25, 25)
local COLOR_SELECCIONADO = Color3.fromRGB(60, 60, 60)
local COLOR_ENTRY = Color3.fromRGB(40, 40, 40)
local COLOR_TU = Color3.fromRGB(50, 80, 100)
local COLOR_MULTI = Color3.fromRGB(30, 100, 85) -- resaltado selección múltiple (verde/agua)

local DISTANCIA_TP_GUARDADO = -500
local ANCHO_BASE = 280
local ALTO_BASE = 248
local MIN_ANCHO = 120
local MIN_ALTO_FRAME = 56
local ID_FONDO = "rbxassetid://79902517665758"

-- Persistencia de la escala de la GUI (writefile/readfile, con pcall; si el executor no los tiene, simplemente no se guarda)
local CONFIG_ESCALA = "AA_toki_config.txt"
local function guardarEscala(valor)
    pcall(function()
        if typeof(writefile) ~= "function" then return end
        writefile(CONFIG_ESCALA, tostring(valor))
    end)
end
local function leerEscalaGuardada()
    local ok, datos = pcall(function()
        if typeof(readfile) ~= "function" then return nil end
        return readfile(CONFIG_ESCALA)
    end)
    if ok and datos then return tonumber(datos) end
    return nil
end

-- ➕ Barra de título + barra de pestañas (Principal / Herramienta)
local ALTO_TABS = 20
local ALTO_SUPERIOR = 22 + ALTO_TABS

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AA.toki"
screenGui.Parent = PlayerGui
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local framePrincipal = Instance.new("Frame")
framePrincipal.Parent = screenGui
framePrincipal.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
framePrincipal.BackgroundTransparency = 0.35
framePrincipal.Size = UDim2.new(0, ANCHO_BASE, 0, ALTO_BASE + ALTO_SUPERIOR)
framePrincipal.Position = UDim2.new(0.02, 0, 0.15, 0)
framePrincipal.Active = true
framePrincipal.Draggable = true
framePrincipal.ClipsDescendants = true
framePrincipal:SetAttribute("AnchoOriginal", ANCHO_BASE)
framePrincipal:SetAttribute("AltoOriginal", ALTO_BASE + ALTO_TABS)

-- Escala global de la GUI (TextBox en pestaña Herramienta)
local escalaUIScale = Instance.new("UIScale")
escalaUIScale.Name = "EscalaGUI"
escalaUIScale.Scale = 1
escalaUIScale.Parent = framePrincipal

local bgImage = Instance.new("ImageLabel")
bgImage.Name = "BackgroundImage"
bgImage.BackgroundTransparency = 1
bgImage.Image = ID_FONDO
bgImage.ImageTransparency = 0.20
bgImage.ScaleType = Enum.ScaleType.Stretch
bgImage.Size = UDim2.new(1, 0, 1, 0)
bgImage.Position = UDim2.new(0, 0, 0, 0)
bgImage.ZIndex = 0
bgImage.Active = false
bgImage.Selectable = false
bgImage.Parent = framePrincipal

local barra = Instance.new("Frame")
barra.Size = UDim2.new(1, 0, 0, 22)
barra.BackgroundColor3 = COLOR_BARRA
barra.BackgroundTransparency = TRANSPARENCIA_BARRA
barra.BorderSizePixel = 1
barra.BorderColor3 = Color3.fromRGB(80, 80, 80)
barra.ZIndex = 10
barra.Parent = framePrincipal

local tituloBarra = Instance.new("TextLabel")
tituloBarra.Size = UDim2.new(0.8, -5, 1, 0)
tituloBarra.Position = UDim2.new(0, 5, 0, 0)
tituloBarra.BackgroundTransparency = 1
tituloBarra.Text = "AA.toki"
tituloBarra.TextColor3 = COLOR_TEXTO
tituloBarra.Font = Enum.Font.GothamBold
tituloBarra.TextSize = 10
tituloBarra.TextXAlignment = Enum.TextXAlignment.Left
tituloBarra.ZIndex = 11
tituloBarra.Parent = barra

local btnMin = Instance.new("TextButton")
btnMin.Size = UDim2.new(0, 26, 0, 22)
btnMin.Position = UDim2.new(1, -26, 0, 0)
btnMin.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
btnMin.BackgroundTransparency = 0.3
btnMin.Text = "-"
btnMin.TextColor3 = Color3.fromRGB(255, 255, 255)
btnMin.Font = Enum.Font.GothamBold
btnMin.TextSize = 11
btnMin.ZIndex = 11
btnMin.Active = true
btnMin.Parent = barra

-- Declaraciones adelantadas (las crean las pestañas más abajo)
local content
local contentHerramienta
local barraTabs
local tabActiva = "principal"

-- ==================================================
-- BARRA DE PESTAÑAS: Principal / Herramienta
-- ==================================================
barraTabs = Instance.new("Frame")
barraTabs.Size = UDim2.new(1, 0, 0, ALTO_TABS)
barraTabs.Position = UDim2.new(0, 0, 0, 22)
barraTabs.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
barraTabs.BackgroundTransparency = 0.4
barraTabs.BorderSizePixel = 0
barraTabs.ZIndex = 10
barraTabs.Parent = framePrincipal

local function crearBotonTab(texto, escalaX)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0.5, -3, 1, -4)
    b.Position = UDim2.new(escalaX, 1, 0, 2)
    b.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    b.BackgroundTransparency = 0.25
    b.Text = texto
    b.TextColor3 = COLOR_TEXTO
    b.Font = Enum.Font.GothamBold
    b.TextSize = 11
    b.ZIndex = 11
    b.Parent = barraTabs
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 4)
    return b
end

local btnTabPrincipal = crearBotonTab("📋 Principal", 0)
local btnTabHerramienta = crearBotonTab("🔧 Herramienta", 0.5)

local function resaltarTab(nombre)
    if nombre == "principal" then
        btnTabPrincipal.BackgroundColor3 = BTN_AQUA_ACTIVA
        btnTabPrincipal.BackgroundTransparency = 0
        btnTabPrincipal.TextColor3 = Color3.fromRGB(15, 15, 15)
        btnTabHerramienta.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
        btnTabHerramienta.BackgroundTransparency = 0.25
        btnTabHerramienta.TextColor3 = COLOR_TEXTO
    else
        btnTabHerramienta.BackgroundColor3 = BTN_AQUA_ACTIVA
        btnTabHerramienta.BackgroundTransparency = 0
        btnTabHerramienta.TextColor3 = Color3.fromRGB(15, 15, 15)
        btnTabPrincipal.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
        btnTabPrincipal.BackgroundTransparency = 0.25
        btnTabPrincipal.TextColor3 = COLOR_TEXTO
    end
end

btnTabPrincipal.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        tabActiva = "principal"
        content.Visible = true
        contentHerramienta.Visible = false
        resaltarTab("principal")
    end
end)

btnTabHerramienta.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        tabActiva = "herramienta"
        content.Visible = false
        contentHerramienta.Visible = true
        resaltarTab("herramienta")
    end
end)

resaltarTab("principal")

content = Instance.new("ScrollingFrame")
content.Name = "Content"
content.BackgroundTransparency = 1
content.Position = UDim2.new(0, 0, 0, ALTO_SUPERIOR)
content.Size = UDim2.new(1, 0, 1, -ALTO_SUPERIOR)
content.ClipsDescendants = true
content.BorderSizePixel = 0
content.ScrollBarThickness = 0
content.ScrollBarImageTransparency = 1
content.ScrollingDirection = Enum.ScrollingDirection.Y
content.AutomaticCanvasSize = Enum.AutomaticSize.Y
content.CanvasSize = UDim2.new(0, 0, 0, 0)
content.ZIndex = 2
content.Parent = framePrincipal

local pad = Instance.new("UIPadding")
pad.PaddingTop = UDim.new(0, 8)
pad.PaddingBottom = UDim.new(0, 12)
pad.PaddingLeft = UDim.new(0, 8)
pad.PaddingRight = UDim.new(0, 8)
pad.Parent = content

local layout = Instance.new("UIListLayout")
layout.FillDirection = Enum.FillDirection.Vertical
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Padding = UDim.new(0, 6)
layout.Parent = content

local function estilizarBoton(btn)
    btn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    btn.BackgroundTransparency = 0.85
    btn.TextColor3 = COLOR_CAFE
    if not btn:FindFirstChildOfClass("UICorner") then
        local c = Instance.new("UICorner")
        c.CornerRadius = UDim.new(0, 4)
        c.Parent = btn
    end
    local stroke = Instance.new("UIStroke")
    stroke.Color = COLOR_BORDE
    stroke.Thickness = 1.5
    stroke.Transparency = 0.05
    stroke.LineJoinMode = Enum.LineJoinMode.Round
    stroke.Parent = btn
    return stroke
end

local function bordeActivo(btn, activo)
    local stroke = btn:FindFirstChildOfClass("UIStroke")
    if not stroke then return end
    if activo then
        stroke.Color = BTN_AQUA_ACTIVA
        stroke.Thickness = 2.5
    else
        stroke.Color = COLOR_BORDE
        stroke.Thickness = 1.5
    end
end

local function filaDosBotones(orden, alto, txtA, txtB, tamTexto)
    tamTexto = tamTexto or 11
    local fila = Instance.new("Frame")
    fila.BackgroundTransparency = 1
    fila.Size = UDim2.new(1, 0, 0, alto)
    fila.LayoutOrder = orden
    fila.Parent = content

    local bA = Instance.new("TextButton")
    bA.Size = UDim2.new(0.5, -3, 1, 0)
    bA.Position = UDim2.new(0, 0, 0, 0)
    bA.Text = txtA
    bA.Font = Enum.Font.GothamBold
    bA.TextSize = tamTexto
    bA.ZIndex = 3
    bA.Parent = fila
    estilizarBoton(bA)

    local bB = Instance.new("TextButton")
    bB.Size = UDim2.new(0.5, -3, 1, 0)
    bB.Position = UDim2.new(0.5, 3, 0, 0)
    bB.Text = txtB
    bB.Font = Enum.Font.GothamBold
    bB.TextSize = tamTexto
    bB.ZIndex = 3
    bB.Parent = fila
    estilizarBoton(bB)

    return bA, bB
end

local statusLabel = Instance.new("TextLabel")
statusLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
statusLabel.BackgroundTransparency = 0.5
statusLabel.Size = UDim2.new(1, 0, 0, 20)
statusLabel.LayoutOrder = 1
statusLabel.Text = "Status: Off | Objetivo: Ninguno"
statusLabel.TextColor3 = COLOR_TEXTO
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 10
statusLabel.Parent = content

local filaManual = Instance.new("Frame")
filaManual.BackgroundTransparency = 1
filaManual.Size = UDim2.new(1, 0, 0, 26)
filaManual.LayoutOrder = 2
filaManual.Parent = content

local txtManual = Instance.new("TextBox")
txtManual.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
txtManual.BackgroundTransparency = 0.3
txtManual.Size = UDim2.new(1, -75, 1, 0)
txtManual.Position = UDim2.new(0, 0, 0, 0)
txtManual.Text = ""
txtManual.PlaceholderText = "Usuario o apodo..."
txtManual.PlaceholderColor3 = Color3.fromRGB(140, 140, 140)
txtManual.TextColor3 = COLOR_TEXTO
txtManual.Font = Enum.Font.Gotham
txtManual.TextSize = 10
txtManual.ClearTextOnFocus = false
txtManual.TextXAlignment = Enum.TextXAlignment.Left
txtManual.Parent = filaManual
Instance.new("UICorner", txtManual).CornerRadius = UDim.new(0, 4)

local btnManualOK = Instance.new("TextButton")
btnManualOK.Size = UDim2.new(0, 58, 1, 0)
btnManualOK.Position = UDim2.new(1, -58, 0, 0)
btnManualOK.Text = "✓ OK"
btnManualOK.Font = Enum.Font.GothamBold
btnManualOK.TextSize = 9
btnManualOK.ZIndex = 3
btnManualOK.Parent = filaManual
estilizarBoton(btnManualOK)

local btnSeleccionarCercano, btnToggleLista = filaDosBotones(3, 26, "🔍 Cercano", "📋 Lista", 9)

-- ☑️ SELECCIÓN MÚLTIPLE (va antes del botón Activar)
local btnSeleccionMultiple = Instance.new("TextButton")
btnSeleccionMultiple.Size = UDim2.new(1, 0, 0, 28)
btnSeleccionMultiple.LayoutOrder = 4
btnSeleccionMultiple.Text = "☑️ SELECCIÓN MÚLTIPLE: OFF"
btnSeleccionMultiple.Font = Enum.Font.GothamBold
btnSeleccionMultiple.TextSize = 10
btnSeleccionMultiple.ZIndex = 3
btnSeleccionMultiple.Parent = content
estilizarBoton(btnSeleccionMultiple)

-- ▶️ FILA DOBLE: ACTIVAR (TP visual) + TP -500
local btnToggle, btnTPGuardar = filaDosBotones(5, 28, "✅ ACTIVAR", "💾 TP -500", 10)

-- 🎯 TOGGLE DEL BOTÓN FLOTANTE (al activarse aparece un botón pequeño que hace el mismo TP -500)
local btnFlotanteToggle = Instance.new("TextButton")
btnFlotanteToggle.Size = UDim2.new(1, 0, 0, 28)
btnFlotanteToggle.LayoutOrder = 6
btnFlotanteToggle.Text = "🎯 FLOTANTE TP: OFF"
btnFlotanteToggle.Font = Enum.Font.GothamBold
btnFlotanteToggle.TextSize = 10
btnFlotanteToggle.ZIndex = 3
btnFlotanteToggle.Parent = content
estilizarBoton(btnFlotanteToggle)

-- 📍 CHECKPOINT (fila doble: encender / apagar y destruir el checkpoint)
local btnCPOn, btnCPOff = filaDosBotones(7, 28, "📍 CP ON", "📍 CP OFF", 9)

local areaLista = Instance.new("Frame")
areaLista.Name = "AreaLista"
areaLista.Size = UDim2.new(1, 0, 0, 0)
areaLista.LayoutOrder = 11
areaLista.BackgroundTransparency = 1
areaLista.Parent = content

local scrollingFrame = Instance.new("ScrollingFrame")
scrollingFrame.Name = "PlayerList"
scrollingFrame.Size = UDim2.new(1, 0, 1, 0)
scrollingFrame.BackgroundColor3 = COLOR_FONDO_LISTA
scrollingFrame.BackgroundTransparency = 0.5
scrollingFrame.BorderSizePixel = 0
scrollingFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
scrollingFrame.ScrollBarThickness = 4
scrollingFrame.ScrollBarImageColor3 = Color3.fromRGB(120, 120, 120)
scrollingFrame.Parent = areaLista

local uiListLayout = Instance.new("UIListLayout")
uiListLayout.FillDirection = Enum.FillDirection.Vertical
uiListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
uiListLayout.SortOrder = Enum.SortOrder.Name
uiListLayout.Padding = UDim.new(0, 6)
uiListLayout.Parent = scrollingFrame

-- ==================================================
-- 🔧 PESTAÑA HERRAMIENTA: FOCUS
-- ==================================================
contentHerramienta = Instance.new("ScrollingFrame")
contentHerramienta.Name = "Herramienta"
contentHerramienta.BackgroundTransparency = 1
contentHerramienta.Position = UDim2.new(0, 0, 0, ALTO_SUPERIOR)
contentHerramienta.Size = UDim2.new(1, 0, 1, -ALTO_SUPERIOR)
contentHerramienta.ClipsDescendants = true
contentHerramienta.BorderSizePixel = 0
contentHerramienta.ScrollBarThickness = 0
contentHerramienta.ScrollBarImageTransparency = 1
contentHerramienta.ScrollingDirection = Enum.ScrollingDirection.Y
contentHerramienta.AutomaticCanvasSize = Enum.AutomaticSize.Y
contentHerramienta.CanvasSize = UDim2.new(0, 0, 0, 0)
contentHerramienta.ZIndex = 2
contentHerramienta.Visible = false
contentHerramienta.Parent = framePrincipal

local padH = Instance.new("UIPadding")
padH.PaddingTop = UDim.new(0, 8)
padH.PaddingBottom = UDim.new(0, 12)
padH.PaddingLeft = UDim.new(0, 8)
padH.PaddingRight = UDim.new(0, 8)
padH.Parent = contentHerramienta

local layoutH = Instance.new("UIListLayout")
layoutH.FillDirection = Enum.FillDirection.Vertical
layoutH.HorizontalAlignment = Enum.HorizontalAlignment.Center
layoutH.SortOrder = Enum.SortOrder.LayoutOrder
layoutH.Padding = UDim.new(0, 6)
layoutH.Parent = contentHerramienta

local focusStatus = Instance.new("TextLabel")
focusStatus.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
focusStatus.BackgroundTransparency = 0.5
focusStatus.Size = UDim2.new(1, 0, 0, 20)
focusStatus.LayoutOrder = 1
focusStatus.Text = "Focus: Off"
focusStatus.TextColor3 = COLOR_TEXTO
focusStatus.Font = Enum.Font.Gotham
focusStatus.TextSize = 10
focusStatus.Parent = contentHerramienta

local lblFocusName = Instance.new("TextLabel")
lblFocusName.BackgroundTransparency = 1
lblFocusName.Size = UDim2.new(1, 0, 0, 16)
lblFocusName.LayoutOrder = 2
lblFocusName.Text = "🎯 Objetivo (nombre de usuario o apodo)"
lblFocusName.TextColor3 = Color3.fromRGB(230, 230, 230)
lblFocusName.Font = Enum.Font.GothamBold
lblFocusName.TextSize = 9
lblFocusName.TextXAlignment = Enum.TextXAlignment.Left
lblFocusName.Parent = contentHerramienta

local txtFocusName = Instance.new("TextBox")
txtFocusName.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
txtFocusName.BackgroundTransparency = 0.3
txtFocusName.Size = UDim2.new(1, 0, 0, 26)
txtFocusName.LayoutOrder = 3
txtFocusName.Text = ""
txtFocusName.PlaceholderText = "Ej: Usuario o @apodo"
txtFocusName.PlaceholderColor3 = Color3.fromRGB(140, 140, 140)
txtFocusName.TextColor3 = COLOR_TEXTO
txtFocusName.Font = Enum.Font.Gotham
txtFocusName.TextSize = 10
txtFocusName.ClearTextOnFocus = false
txtFocusName.TextXAlignment = Enum.TextXAlignment.Left
txtFocusName.Parent = contentHerramienta
Instance.new("UICorner", txtFocusName).CornerRadius = UDim.new(0, 4)

local lblFocusVel = Instance.new("TextLabel")
lblFocusVel.BackgroundTransparency = 1
lblFocusVel.Size = UDim2.new(1, 0, 0, 16)
lblFocusVel.LayoutOrder = 4
lblFocusVel.Text = "⚡ Velocidad (segundos por foco; sin límite; más bajo = más rápido)"
lblFocusVel.TextColor3 = Color3.fromRGB(230, 230, 230)
lblFocusVel.Font = Enum.Font.GothamBold
lblFocusVel.TextSize = 9
lblFocusVel.TextXAlignment = Enum.TextXAlignment.Left
lblFocusVel.Parent = contentHerramienta

local txtFocusVel = Instance.new("TextBox")
txtFocusVel.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
txtFocusVel.BackgroundTransparency = 0.3
txtFocusVel.Size = UDim2.new(1, 0, 0, 26)
txtFocusVel.LayoutOrder = 5
txtFocusVel.Text = "0.2"
txtFocusVel.PlaceholderText = "0.2"
txtFocusVel.PlaceholderColor3 = Color3.fromRGB(140, 140, 140)
txtFocusVel.TextColor3 = COLOR_TEXTO
txtFocusVel.Font = Enum.Font.Gotham
txtFocusVel.TextSize = 10
txtFocusVel.ClearTextOnFocus = false
txtFocusVel.TextXAlignment = Enum.TextXAlignment.Left
txtFocusVel.Parent = contentHerramienta
Instance.new("UICorner", txtFocusVel).CornerRadius = UDim.new(0, 4)

local btnFocusToggle = Instance.new("TextButton")
btnFocusToggle.Size = UDim2.new(1, 0, 0, 28)
btnFocusToggle.LayoutOrder = 6
btnFocusToggle.Text = "🔧 FOCUS: OFF"
btnFocusToggle.Font = Enum.Font.GothamBold
btnFocusToggle.TextSize = 10
btnFocusToggle.ZIndex = 3
btnFocusToggle.Parent = contentHerramienta
estilizarBoton(btnFocusToggle)

local lblEscala = Instance.new("TextLabel")
lblEscala.BackgroundTransparency = 1
lblEscala.Size = UDim2.new(1, 0, 0, 16)
lblEscala.LayoutOrder = 7
lblEscala.Text = "🔍 Tamaño de la GUI (%) y botones"
lblEscala.TextColor3 = Color3.fromRGB(230, 230, 230)
lblEscala.Font = Enum.Font.GothamBold
lblEscala.TextSize = 9
lblEscala.TextXAlignment = Enum.TextXAlignment.Left
lblEscala.Parent = contentHerramienta

local txtEscala = Instance.new("TextBox")
txtEscala.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
txtEscala.BackgroundTransparency = 0.3
txtEscala.Size = UDim2.new(1, 0, 0, 24)
txtEscala.LayoutOrder = 8
txtEscala.Text = "100"
txtEscala.PlaceholderText = "100"
txtEscala.PlaceholderColor3 = Color3.fromRGB(140, 140, 140)
txtEscala.TextColor3 = COLOR_TEXTO
txtEscala.Font = Enum.Font.Gotham
txtEscala.TextSize = 10
txtEscala.ClearTextOnFocus = false
txtEscala.TextXAlignment = Enum.TextXAlignment.Left
txtEscala.Parent = contentHerramienta
Instance.new("UICorner", txtEscala).CornerRadius = UDim.new(0, 4)

local function aplicarEscalaGUI()
    local v = tonumber(txtEscala.Text)
    if not v or v <= 0 then
        txtEscala.Text = "100"
        escalaUIScale.Scale = 1
        return
    end
    local factor = math.clamp(v / 100, 0.4, 2.5) -- 40% a 250% para que no se rompa
    txtEscala.Text = tostring(math.floor(factor * 100 + 0.5))
    escalaUIScale.Scale = factor
    guardarEscala(math.floor(factor * 100 + 0.5))
end

txtEscala.FocusLost:Connect(aplicarEscalaGUI)

-- Restaurar la escala guardada en la siguiente ejecución
local escalaGuardada = leerEscalaGuardada()
if escalaGuardada and escalaGuardada > 0 then
    txtEscala.Text = tostring(math.floor(escalaGuardada + 0.5))
    aplicarEscalaGUI()
end

local letraA = Instance.new("TextLabel")
letraA.Size = UDim2.new(1, -28, 0, 16)
letraA.Position = UDim2.new(0, 6, 1, -16)
letraA.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
letraA.BackgroundTransparency = 0.5
letraA.Text = "A"
letraA.TextColor3 = Color3.fromRGB(255, 255, 255)
letraA.Font = Enum.Font.GothamBold
letraA.TextSize = 12
letraA.TextTransparency = 0.3
letraA.TextXAlignment = Enum.TextXAlignment.Left
letraA.ZIndex = 12
letraA.Parent = framePrincipal

local gripResize = Instance.new("TextButton")
gripResize.Size = UDim2.new(0, 16, 0, 16)
gripResize.Position = UDim2.new(1, -18, 1, -18)
gripResize.BackgroundColor3 = Color3.fromRGB(90, 90, 90)
gripResize.BackgroundTransparency = 0.4
gripResize.Text = "◢"
gripResize.TextColor3 = Color3.fromRGB(255, 255, 255)
gripResize.Font = Enum.Font.GothamBold
gripResize.TextSize = 10
gripResize.Active = true
gripResize.ZIndex = 20
gripResize.Parent = framePrincipal
Instance.new("UICorner", gripResize).CornerRadius = UDim.new(0, 4)

local redimensionando = false
local inicioMouse = Vector2.new()
local inicioTamano = Vector2.new()

gripResize.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        redimensionando = true
        inicioMouse = Vector2.new(input.Position.X, input.Position.Y)
        inicioTamano = Vector2.new(framePrincipal.Size.X.Offset, framePrincipal.Size.Y.Offset)
        framePrincipal.Draggable = false
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if redimensionando and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = Vector2.new(input.Position.X, input.Position.Y) - inicioMouse
        local nuevoAncho = math.max(MIN_ANCHO, inicioTamano.X + delta.X)
        local nuevoAlto = math.max(MIN_ALTO_FRAME, inicioTamano.Y + delta.Y)
        framePrincipal.Size = UDim2.new(0, nuevoAncho, 0, nuevoAlto)
        framePrincipal:SetAttribute("AnchoOriginal", nuevoAncho)
        framePrincipal:SetAttribute("AltoOriginal", nuevoAlto - 22 - ALTO_TABS)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if (input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch) and redimensionando then
        redimensionando = false
        framePrincipal.Draggable = true
    end
end)

-- ==================================================
-- 🎯 BOTÓN FLOTANTE PEQUEÑO (mismo TP -500; arrastrable)
-- ==================================================
local flotanteActivo = false
local btnFlotante = Instance.new("TextButton")
btnFlotante.Name = "BotonFlotanteTP"
btnFlotante.Size = UDim2.new(0, 42, 0, 42)
btnFlotante.Position = UDim2.new(0.78, 0, 0.5, 0)
btnFlotante.BackgroundColor3 = BTN_AQUA_ACTIVA
btnFlotante.BackgroundTransparency = 0
btnFlotante.AutoButtonColor = false
btnFlotante.Text = "⬇️"
btnFlotante.TextColor3 = Color3.fromRGB(15, 15, 15)
btnFlotante.Font = Enum.Font.GothamBold
btnFlotante.TextSize = 15
btnFlotante.Active = false -- sin pulsación nativa; la entrada se maneja con UserInputService
btnFlotante.Draggable = false
btnFlotante.Visible = false
btnFlotante.ZIndex = 50
btnFlotante.Parent = screenGui
Instance.new("UICorner", btnFlotante).CornerRadius = UDim.new(1, 0)
local strokeFlotante = Instance.new("UIStroke")
strokeFlotante.Color = Color3.fromRGB(255, 255, 255)
strokeFlotante.Thickness = 1.5
strokeFlotante.Parent = btnFlotante

-- Estado del arrastre del botón flotante
local FLOT_UMBRAL = 10 -- píxeles; por encima es arrastre, por debajo es clic/tap
local flotPresionado = false
local flotArrastrando = false
local flotPosInicio = Vector2.new()
local flotBtnInicio = Vector2.new()

local minimizado = false
local function alternarMinimizar()
    minimizado = not minimizado
    local ancho = framePrincipal:GetAttribute("AnchoOriginal")
    local alto = framePrincipal:GetAttribute("AltoOriginal")
    if minimizado then
        content.Visible = false
        contentHerramienta.Visible = false
        barraTabs.Visible = false
        gripResize.Visible = false
        letraA.Visible = false
        framePrincipal.Size = UDim2.new(0, ancho, 0, 22)
        btnMin.Text = "+"
    else
        barraTabs.Visible = true
        if tabActiva == "principal" then
            content.Visible = true
            contentHerramienta.Visible = false
        else
            content.Visible = false
            contentHerramienta.Visible = true
        end
        gripResize.Visible = true
        letraA.Visible = true
        framePrincipal.Size = UDim2.new(0, ancho, 0, alto + 22)
        btnMin.Text = "-"
    end
end

btnMin.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        alternarMinimizar()
    end
end)

local jugadorSeleccionado = nil
local teleportEnabled = false
local listaAbierta = false
local originalPositions = {}

local lastPosition = nil

local entradasLista = {}

-- ☑️ SELECCIÓN MÚLTIPLE: estado
local seleccionMultipleActiva = false
local seleccionados = {} -- [Player] = true

-- 🔄 AUTO RECONEXIÓN: si un objetivo sale del servidor y vuelve a entrar,
-- se vuelve a seleccionar automáticamente (por nombre de usuario).
local pendingSingleName = nil -- nombre del objetivo único que salió
local reconexionPendienteMulti = {} -- [nombre] = true, para selección múltiple
local UMBRAL_ARRASTRE = 10 -- píxeles; por debajo se considera clic/toca, por encima scroll

local function contarSeleccionados()
    local c = 0
    for _ in pairs(seleccionados) do c = c + 1 end
    return c
end

local function hayObjetivosActivos()
    if seleccionMultipleActiva then
        return next(seleccionados) ~= nil
    end
    return jugadorSeleccionado ~= nil
end

local function iterarObjetivos(fn)
    if seleccionMultipleActiva then
        for plr, _ in pairs(seleccionados) do
            if plr and plr.Parent then fn(plr) end
        end
    elseif jugadorSeleccionado then
        fn(jugadorSeleccionado)
    end
end

-- ==================================================
-- 🔄 ESTADOS DE BOTONES
-- ==================================================
local function actualizarBotonToggle()
    if teleportEnabled then
        bordeActivo(btnToggle, true)
        btnToggle.Text = "❌ DESACTIVAR"
    else
        bordeActivo(btnToggle, false)
        btnToggle.Text = "✅ ACTIVAR"
    end
end

local function actualizarBotonSeleccionMultiple()
    if seleccionMultipleActiva then
        bordeActivo(btnSeleccionMultiple, true)
        btnSeleccionMultiple.Text = "☑️ MÚLTIPLE: ON (" .. contarSeleccionados() .. ")"
    else
        bordeActivo(btnSeleccionMultiple, false)
        btnSeleccionMultiple.Text = "☑️ SELECCIÓN MÚLTIPLE: OFF"
    end
end

-- ==================================================
-- 🎯 OBJETIVO COMPARTIDO
-- ==================================================
local actualizarListaJugadores

local function refrescarColoresLista()
    for plr, entry in pairs(entradasLista) do
        if entry and entry.Parent then
            local nameLabel = entry:FindFirstChildOfClass("TextLabel")
            local baseTexto = plr.DisplayName .. " (@" .. plr.Name .. ")" .. (plr == LocalPlayer and "  • TÚ" or "")
            if seleccionMultipleActiva and seleccionados[plr] then
                entry.BackgroundColor3 = COLOR_MULTI
                if nameLabel then nameLabel.Text = "✓ " .. baseTexto end
            elseif plr == jugadorSeleccionado then
                entry.BackgroundColor3 = COLOR_SELECCIONADO
                if nameLabel then nameLabel.Text = baseTexto end
            elseif plr == LocalPlayer then
                entry.BackgroundColor3 = COLOR_TU
                if nameLabel then nameLabel.Text = baseTexto end
            else
                entry.BackgroundColor3 = COLOR_ENTRY
                if nameLabel then nameLabel.Text = baseTexto end
            end
        end
    end
end

local function establecerObjetivo(plr)
    if plr == jugadorSeleccionado then return end
    jugadorSeleccionado = plr
    pendingSingleName = nil -- el usuario cambió/quitó el objetivo, cancelar reconexión automática
    refrescarColoresLista()
    if plr then
        statusLabel.Text = "Objetivo: " .. plr.Name
        statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
    else
        statusLabel.Text = "Status: Off | Objetivo: Ninguno"
        statusLabel.TextColor3 = COLOR_TEXTO
    end
end

-- ☑️ Alternar un jugador dentro/ fuera del set de selección múltiple
local function alternarSeleccionMultiple(plr)
    if plr == LocalPlayer then return end -- no te seleccionas a ti mismo
    if seleccionados[plr] then
        seleccionados[plr] = nil
    else
        seleccionados[plr] = true
    end
    refrescarColoresLista()
    actualizarBotonSeleccionMultiple()
end

function actualizarListaJugadores()
    entradasLista = {}
    for _, child in ipairs(scrollingFrame:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end
    local listaJugadores = Players:GetPlayers()
    for _, plr in ipairs(listaJugadores) do
        local playerEntry = Instance.new("Frame")
        playerEntry.Size = UDim2.new(1, 0, 0, 30)
        playerEntry.BackgroundColor3 = (jugadorSeleccionado == plr) and COLOR_SELECCIONADO or (plr == LocalPlayer and COLOR_TU or COLOR_ENTRY)
        playerEntry.BackgroundTransparency = 0.2
        playerEntry.BorderSizePixel = 0
        playerEntry.Parent = scrollingFrame
        Instance.new("UICorner", playerEntry).CornerRadius = UDim.new(0, 4)
        entradasLista[plr] = playerEntry
        local nameLabel = Instance.new("TextLabel")
        nameLabel.Size = UDim2.new(1, -15, 1, 0)
        nameLabel.Position = UDim2.new(0, 8, 0, 0)
        nameLabel.BackgroundTransparency = 1
        nameLabel.Text = plr.DisplayName .. " (@" .. plr.Name .. ")" .. (plr == LocalPlayer and "  • TÚ" or "")
        nameLabel.TextColor3 = COLOR_TEXTO
        nameLabel.Font = Enum.Font.GothamSemibold
        nameLabel.TextSize = 11
        nameLabel.TextXAlignment = Enum.TextXAlignment.Left
        nameLabel.Parent = playerEntry
        -- 🖱️ Detección CLIC vs SCROLL: sólo selecciona al SOLTAR y si no hubo arrastre.
        -- Así puedes arrastrar la lista para hacer scroll sin que se seleccione nadie.
        local pressStart = nil
        playerEntry.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                pressStart = Vector2.new(input.Position.X, input.Position.Y)
            end
        end)
        playerEntry.InputChanged:Connect(function(input)
            if pressStart and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                local delta = (Vector2.new(input.Position.X, input.Position.Y) - pressStart).Magnitude
                if delta > UMBRAL_ARRASTRE then pressStart = nil end -- es scroll, cancelar clic
            end
        end)
        playerEntry.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                if pressStart then
                    local delta = (Vector2.new(input.Position.X, input.Position.Y) - pressStart).Magnitude
                    pressStart = nil
                    if delta <= UMBRAL_ARRASTRE then
                        if seleccionMultipleActiva then
                            alternarSeleccionMultiple(plr)
                        else
                            establecerObjetivo(plr)
                        end
                    end
                end
            end
        end)
    end
    refrescarColoresLista() -- aplicar ✓ / color a los ya seleccionados
    scrollingFrame.CanvasSize = UDim2.new(0, 0, 0, #listaJugadores * 36)
end

Players.PlayerAdded:Connect(function(plr)
    actualizarListaJugadores()
    -- 🔄 Si este jugador salió estando seleccionado y vuelve a entrar, re-seleccionarlo
    if pendingSingleName == plr.Name then
        pendingSingleName = nil
        establecerObjetivo(plr)
        statusLabel.Text = "🔄 Re-seleccionado: " .. plr.Name
        statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
    elseif reconexionPendienteMulti[plr.Name] then
        reconexionPendienteMulti[plr.Name] = nil
        if plr ~= LocalPlayer then
            seleccionados[plr] = true
            actualizarBotonSeleccionMultiple()
            refrescarColoresLista()
            statusLabel.Text = "🔄 Re-añadido: " .. plr.Name .. " (total " .. contarSeleccionados() .. ")"
            statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
        end
    end
end)

Players.PlayerRemoving:Connect(function(plr)
    entradasLista[plr] = nil
    originalPositions[plr] = nil
    if plr == jugadorSeleccionado then
        -- 🔄 El objetivo único salió: marcar para re-seleccionar al volver (script sigue encendido)
        pendingSingleName = plr.Name
        jugadorSeleccionado = nil
        actualizarListaJugadores()
        refrescarColoresLista()
        actualizarBotonSeleccionMultiple()
        statusLabel.Text = "⏳ " .. plr.Name .. " salió — esperando reconexión..."
        statusLabel.TextColor3 = Color3.fromRGB(255, 220, 120)
    else
        if seleccionados[plr] then
            reconexionPendienteMulti[plr.Name] = true
            seleccionados[plr] = nil
            actualizarBotonSeleccionMultiple()
        end
        actualizarListaJugadores()
    end
end)

local function obtenerJugadorMasCercano()
    local miCaracter = LocalPlayer.Character
    if not miCaracter or not miCaracter:FindFirstChild("HumanoidRootPart") then return nil end
    local miPos = miCaracter.HumanoidRootPart.Position
    local distanciaMinima = math.huge
    local jugadorCercano = nil
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
            local dist = (miPos - plr.Character.HumanoidRootPart.Position).Magnitude
            if dist < distanciaMinima then distanciaMinima = dist; jugadorCercano = plr end
        end
    end
    return jugadorCercano
end

local function buscarJugadorPorNombre(texto)
    texto = texto:lower():gsub("^%s+", ""):gsub("%s+$", "")
    if texto == "" then return nil end
    for _, plr in pairs(Players:GetPlayers()) do
        if plr.Name:lower() == texto or plr.DisplayName:lower() == texto then return plr end
    end
    for _, plr in pairs(Players:GetPlayers()) do
        if plr.Name:lower():find(texto, 1, true) or plr.DisplayName:lower():find(texto, 1, true) then return plr end
    end
    return nil
end

local function seleccionarManual()
    local encontrado = buscarJugadorPorNombre(txtManual.Text)
    if encontrado then
        if seleccionMultipleActiva then
            alternarSeleccionMultiple(encontrado)
            statusLabel.Text = (seleccionados[encontrado] and "✓ Añadido: " or "➖ Quitado: ") .. encontrado.Name .. "  (total " .. contarSeleccionados() .. ")"
            statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
        else
            establecerObjetivo(encontrado)
            statusLabel.Text = "Objetivo: " .. encontrado.Name .. " (" .. encontrado.DisplayName .. ")"
            statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
        end
    else
        statusLabel.Text = "❌ No se encontró: " .. txtManual.Text
        statusLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
    end
end

btnManualOK.MouseButton1Click:Connect(seleccionarManual)
txtManual.FocusLost:Connect(function(enter) if enter then seleccionarManual() end end)

-- ☑️ Teleport visual: aplica a objetivo único O a todos los seleccionados
local function teleportarJugadorSeleccionado()
    local char = LocalPlayer.Character
    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
    local myHRP = char.HumanoidRootPart
    iterarObjetivos(function(target)
        if target and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
            local tHRP = target.Character.HumanoidRootPart
            if not originalPositions[target] then originalPositions[target] = tHRP.CFrame end
            local nuevaPosicion = myHRP.CFrame * CFrame.new(0, 0, -3)
            tHRP.CFrame = CFrame.lookAt(nuevaPosicion.Position, myHRP.Position) * CFrame.Angles(0, math.rad(180), 0)
        end
    end)
end

local function restaurarPosicionOriginal()
    for target, cf in pairs(originalPositions) do
        if target and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
            target.Character.HumanoidRootPart.CFrame = cf
        end
    end
    originalPositions = {}
end

-- ☑️ Botón SELECCIÓN MÚLTIPLE
btnSeleccionMultiple.MouseButton1Click:Connect(function()
    seleccionMultipleActiva = not seleccionMultipleActiva
    if seleccionMultipleActiva then
        -- Lleva el objetivo único actual al set múltiple
        if jugadorSeleccionado and jugadorSeleccionado ~= LocalPlayer then
            seleccionados[jugadorSeleccionado] = true
        end
        bordeActivo(btnSeleccionMultiple, true)
        statusLabel.Text = "☑️ Modo múltiple ON — toca jugadores en la lista"
        statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
    else
        seleccionados = {}
        reconexionPendienteMulti = {}
        bordeActivo(btnSeleccionMultiple, false)
        statusLabel.Text = "Status: Listo"
        statusLabel.TextColor3 = COLOR_TEXTO
    end
    actualizarBotonSeleccionMultiple()
    refrescarColoresLista()
end)

-- ==================================================
-- 💾 TP -500
-- ==================================================
local function guardarYTeletransportar()
    local character = LocalPlayer.Character
    if not character or not character:FindFirstChild("HumanoidRootPart") then
        statusLabel.Text = "❌ Sin personaje"; task.delay(1.5, function() statusLabel.Text = "Status: Listo" end); return
    end
    lastPosition = character.HumanoidRootPart.Position
    statusLabel.Text = "✅ Posición guardada!"
    task.wait(0.3)
    character:PivotTo(CFrame.new(lastPosition + Vector3.new(0, DISTANCIA_TP_GUARDADO, 0)))
    statusLabel.Text = "✅ ¡TP -500!"
    task.delay(1.2, function() statusLabel.Text = "Status: Listo" end)
end

btnTPGuardar.MouseButton1Click:Connect(guardarYTeletransportar)

-- Toggle: muestra/oculta el botón flotante; al pulsarlo hace el mismo TP -500
btnFlotanteToggle.MouseButton1Click:Connect(function()
    flotanteActivo = not flotanteActivo
    if flotanteActivo then
        btnFlotanteToggle.Text = "🎯 FLOTANTE TP: ON"
        bordeActivo(btnFlotanteToggle, true)
        btnFlotante.Visible = true
        statusLabel.Text = "🎯 Botón flotante activo (TP -500)"
        statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
    else
        btnFlotanteToggle.Text = "🎯 FLOTANTE TP: OFF"
        bordeActivo(btnFlotanteToggle, false)
        btnFlotante.Visible = false
        statusLabel.Text = "Status: Listo"
        statusLabel.TextColor3 = COLOR_TEXTO
    end
end)

-- Entrada global: distinguir toque (TP -500) de arrastre (mover el botón)
local function puntoEnFlotante(p)
    local pos = btnFlotante.AbsolutePosition
    local tam = btnFlotante.AbsoluteSize
    return p.X >= pos.X and p.X <= pos.X + tam.X and p.Y >= pos.Y and p.Y <= pos.Y + tam.Y
end

UserInputService.InputBegan:Connect(function(input)
    if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then return end
    if not (flotanteActivo and btnFlotante.Visible) then return end
    local p = Vector2.new(input.Position.X, input.Position.Y)
    if puntoEnFlotante(p) then
        flotPresionado = true
        flotArrastrando = false
        flotPosInicio = p
        flotBtnInicio = btnFlotante.AbsolutePosition - btnFlotante.Parent.AbsolutePosition
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if not flotPresionado then return end
    if not flotanteActivo then flotPresionado = false; return end
    if input.UserInputType ~= Enum.UserInputType.MouseMovement and input.UserInputType ~= Enum.UserInputType.Touch then return end
    local p = Vector2.new(input.Position.X, input.Position.Y)
    local delta = p - flotPosInicio
    if delta.Magnitude > FLOT_UMBRAL then flotArrastrando = true end
    if flotArrastrando then
        btnFlotante.Position = UDim2.new(0, flotBtnInicio.X + delta.X, 0, flotBtnInicio.Y + delta.Y)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then return end
    if flotanteActivo and flotPresionado and not flotArrastrando then
        task.spawn(guardarYTeletransportar)
    end
    flotPresionado = false
    flotArrastrando = false
end)

-- ==================================================
-- 📍 CHECKPOINT: triángulo que sigue en X/Z y regreso al revivir
-- ==================================================
local checkpointEnabled = false
local checkpointGroup = nil
local pivotPart = nil
local checkpointY = nil
local checkpointWedges = {}

local function crearCheckpoint()
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hip = (hum and hum.HipHeight) or 0
    if checkpointGroup then checkpointGroup:Destroy() end
    checkpointWedges = {}
    checkpointY = hrp.Position.Y - hip - 1
    checkpointGroup = Instance.new("Model")
    checkpointGroup.Name = "TrianguloEquilatero_Checkpoint"
    pivotPart = Instance.new("Part")
    pivotPart.Size = Vector3.new(0.1, 0.1, 0.1)
    pivotPart.Anchored = true
    pivotPart.CanCollide = false
    pivotPart.Transparency = 1
    pivotPart.Position = Vector3.new(hrp.Position.X, checkpointY, hrp.Position.Z)
    pivotPart.Parent = checkpointGroup
    checkpointGroup.PrimaryPart = pivotPart
    local posCentral = pivotPart.Position
    for i = 0, 2 do
        local wedge = Instance.new("WedgePart")
        wedge.Size = Vector3.new(3, 0.15, 3)
        wedge.Anchored = true
        wedge.CanCollide = false
        wedge.Transparency = 0.75
        wedge.BrickColor = BrickColor.new("Institutional White")
        wedge.CFrame = CFrame.new(posCentral) * CFrame.Angles(0, math.rad(i * 120), 0)
        wedge.Parent = checkpointGroup
        table.insert(checkpointWedges, wedge)
    end
    checkpointGroup.Parent = workspace
    return true
end

local function actualizarCheckpoint()
    if not (checkpointEnabled and checkpointGroup and pivotPart) then return end
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local posCentral = Vector3.new(hrp.Position.X, checkpointY, hrp.Position.Z)
    pivotPart.Position = posCentral
    for indice, wedge in ipairs(checkpointWedges) do
        if wedge and wedge.Parent then
            wedge.CFrame = CFrame.new(posCentral) * CFrame.Angles(0, math.rad((indice - 1) * 120), 0)
        end
    end
end

RunService.Heartbeat:Connect(actualizarCheckpoint)

btnCPOn.MouseButton1Click:Connect(function()
    if crearCheckpoint() then
        checkpointEnabled = true
        btnCPOn.Text = "📍 CP ON"
        bordeActivo(btnCPOn, true)
        btnCPOff.Text = "📍 CP OFF"
        bordeActivo(btnCPOff, false)
        statusLabel.Text = "📍 Checkpoint activo"
        statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
    else
        statusLabel.Text = "❌ Sin personaje"
        statusLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
    end
end)

btnCPOff.MouseButton1Click:Connect(function()
    checkpointEnabled = false
    if checkpointGroup then checkpointGroup:Destroy() end
    checkpointGroup = nil
    pivotPart = nil
    checkpointWedges = {}
    btnCPOn.Text = "📍 CP ON"
    bordeActivo(btnCPOn, false)
    btnCPOff.Text = "📍 CP OFF"
    bordeActivo(btnCPOff, true)
    statusLabel.Text = "📍 Checkpoint apagado"
    statusLabel.TextColor3 = COLOR_TEXTO
end)

LocalPlayer.CharacterAdded:Connect(function(newChar)
    if not (checkpointEnabled and pivotPart) then return end
    local newHRP = newChar:WaitForChild("HumanoidRootPart", 3)
    if newHRP then
        newHRP.CFrame = CFrame.new(pivotPart.Position + Vector3.new(0, 3, 0))
    end
end)

local function onCharacterAdded(character)
    character:WaitForChild("Humanoid").Died:Connect(function()
        task.wait(0.5)
        if checkpointEnabled then return end -- si el checkpoint está ON, él maneja el regreso
        if lastPosition then
            local hrp = character:WaitForChild("HumanoidRootPart", 10)
            if hrp then character:PivotTo(CFrame.new(lastPosition)) end
        end
    end)
end
LocalPlayer.CharacterAdded:Connect(onCharacterAdded)
if LocalPlayer.Character then onCharacterAdded(LocalPlayer.Character) end

-- ==================================================
-- 🖱️ LISTA
-- ==================================================
btnToggleLista.MouseButton1Click:Connect(function()
    listaAbierta = not listaAbierta
    local ancho = framePrincipal.Size.X.Offset
    local altoBase = framePrincipal:GetAttribute("AltoOriginal") or ALTO_BASE
    framePrincipal:SetAttribute("AnchoOriginal", ancho)
    if listaAbierta then
        areaLista.Size = UDim2.new(1, 0, 0, 180)
        framePrincipal.Size = UDim2.new(0, ancho, 0, altoBase + 22 + 180)
        btnToggleLista.Text = "📋 Cerrar"
        actualizarListaJugadores()
    else
        areaLista.Size = UDim2.new(1, 0, 0, 0)
        framePrincipal.Size = UDim2.new(0, ancho, 0, altoBase + 22)
        btnToggleLista.Text = "📋 Lista"
    end
end)

btnSeleccionarCercano.MouseButton1Click:Connect(function()
    local cercano = obtenerJugadorMasCercano()
    if cercano then
        if seleccionMultipleActiva then
            alternarSeleccionMultiple(cercano)
            statusLabel.Text = (seleccionados[cercano] and "✓ Añadido cercano: " or "➖ Quitado: ") .. cercano.Name .. "  (total " .. contarSeleccionados() .. ")"
            statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
        else
            establecerObjetivo(cercano)
        end
    else
        establecerObjetivo(nil)
        statusLabel.Text = "No se encontró jugador"
        statusLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
    end
end)

btnToggle.MouseButton1Click:Connect(function()
    if teleportEnabled then
        teleportEnabled = false
        statusLabel.Text = "Status: Off | Objetivo: " .. (jugadorSeleccionado and jugadorSeleccionado.Name or "Ninguno")
        statusLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
        restaurarPosicionOriginal()
    else
        if not hayObjetivosActivos() then
            statusLabel.Text = "¡Selecciona un jugador primero!"
            statusLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
            return
        end
        teleportEnabled = true
        if seleccionMultipleActiva then
            statusLabel.Text = "✅ TP visual ON x" .. contarSeleccionados()
        else
            statusLabel.Text = "✅ Activo | Objetivo: " .. jugadorSeleccionado.Name
        end
        statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
    end
    actualizarBotonToggle()
end)

task.spawn(function()
    while true do
        if teleportEnabled and hayObjetivosActivos() then teleportarJugadorSeleccionado() end
        task.wait(0.1)
    end
end)

task.wait(0.3)
actualizarListaJugadores()

-- ==================================================
-- 🔧 FOCUS: teletransportarse al objetivo + empujar (Push); velocidad configurable sin límite
-- ==================================================
local focusActivo = false
local focusThread = nil
local objetivoFocus = nil

local function notificarFocus(titulo, texto, duracion)
    pcall(function()
        StarterGui:SetCore("SendNotification", { Title = titulo, Text = texto, Duration = duracion or 2 })
    end)
end

local function getRaizJugador(jugador)
    local char = jugador and jugador.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function teletransportarAlObjetivo(target)
    pcall(function()
        local miRaiz = getRaizJugador(LocalPlayer)
        local raizObjetivo = getRaizJugador(target)
        if miRaiz and raizObjetivo then
            miRaiz.Velocity = Vector3.new(0, 0, 0)
            miRaiz.CFrame = raizObjetivo.CFrame + Vector3.new(0, 2, 0)
        end
    end)
end

local function empujarObjetivo(target)
    pcall(function()
        local mochila = LocalPlayer:FindFirstChildOfClass("Backpack")
        local herramienta = (LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Push"))
            or (mochila and mochila:FindFirstChild("Push"))
        if herramienta and herramienta:FindFirstChild("PushTool") then
            herramienta.PushTool:FireServer(target.Character)
        end
    end)
end

local function obtenerObjetivoFocus()
    local nombre = txtFocusName.Text:lower():gsub("^%s+", ""):gsub("%s+$", "")
    if nombre == "" then return nil end
    for _, jugador in ipairs(Players:GetPlayers()) do
        if jugador ~= LocalPlayer then
            if jugador.Name:lower():find(nombre, 1, true) or jugador.DisplayName:lower():find(nombre, 1, true) then
                return jugador
            end
        end
    end
    return nil
end

local function obtenerVelocidadFocus()
    local v = tonumber(txtFocusVel.Text)
    if not v or v <= 0 then return 0.2 end
    return v
end

local function apagarFocus()
    focusActivo = false
    objetivoFocus = nil
    if focusThread then task.cancel(focusThread); focusThread = nil end
    btnFocusToggle.Text = "🔧 FOCUS: OFF"
    btnFocusToggle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    btnFocusToggle.BackgroundTransparency = 0.85
    btnFocusToggle.TextColor3 = COLOR_CAFE
    focusStatus.Text = "Focus: Off"
    focusStatus.TextColor3 = COLOR_TEXTO
end

btnFocusToggle.MouseButton1Click:Connect(function()
    if focusActivo then
        apagarFocus()
        notificarFocus("Focus", "Desactivado", 2)
        return
    end

    local objetivo = obtenerObjetivoFocus()
    if not objetivo then
        focusStatus.Text = "❌ Jugador no encontrado"
        focusStatus.TextColor3 = Color3.fromRGB(255, 120, 120)
        notificarFocus("Error", "Jugador no encontrado", 3)
        task.wait(1.2)
        focusStatus.Text = "Focus: Off"
        focusStatus.TextColor3 = COLOR_TEXTO
        return
    end

    objetivoFocus = objetivo
    focusActivo = true
    btnFocusToggle.Text = "🔧 FOCUS: ON"
    btnFocusToggle.BackgroundColor3 = Color3.fromRGB(0, 110, 0)
    btnFocusToggle.BackgroundTransparency = 0
    btnFocusToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
    focusStatus.Text = "🔧 Focus ON: " .. objetivo.Name
    focusStatus.TextColor3 = Color3.fromRGB(180, 255, 230)
    notificarFocus("Focus", "Siguiendo a: " .. objetivo.Name, 3)

    focusThread = task.spawn(function()
        while focusActivo do
            local target = obtenerObjetivoFocus() or objetivoFocus
            if target and target.Character and LocalPlayer.Character then
                teletransportarAlObjetivo(target)
                empujarObjetivo(target)
            else
                apagarFocus()
                notificarFocus("Focus", "Objetivo no disponible; desactivado", 2)
                break
            end
            task.wait(obtenerVelocidadFocus())
        end
    end)
end)

print("✅ AA.toki v39 cargado correctamente")
