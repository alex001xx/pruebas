-- ==================================================
-- 📋 AA.toki | v34 (checkpoint fijo con suelo; flotante TP -500; death/abrazo eliminados)
-- ==================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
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
local ANCHO_BASE = 340
local ALTO_BASE = 288
local MIN_ANCHO = 150
local MIN_ALTO_FRAME = 70
local ID_FONDO = "rbxassetid://79902517665758"

-- ➕ Alto de la barra de título (pestañas eliminadas)
local ALTO_SUPERIOR = 22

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
framePrincipal:SetAttribute("AltoOriginal", ALTO_BASE)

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
tituloBarra.TextSize = 11
tituloBarra.TextXAlignment = Enum.TextXAlignment.Left
tituloBarra.ZIndex = 11
tituloBarra.Parent = barra

local btnMin = Instance.new("TextButton")
btnMin.Size = UDim2.new(0, 22, 0, 22)
btnMin.Position = UDim2.new(1, -22, 0, 0)
btnMin.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
btnMin.BackgroundTransparency = 0.3
btnMin.Text = "-"
btnMin.TextColor3 = Color3.fromRGB(255, 255, 255)
btnMin.Font = Enum.Font.GothamBold
btnMin.TextSize = 13
btnMin.ZIndex = 11
btnMin.Parent = barra


local content = Instance.new("ScrollingFrame")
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
statusLabel.Size = UDim2.new(1, 0, 0, 24)
statusLabel.LayoutOrder = 1
statusLabel.Text = "Status: Off | Objetivo: Ninguno"
statusLabel.TextColor3 = COLOR_TEXTO
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 11
statusLabel.Parent = content

local filaManual = Instance.new("Frame")
filaManual.BackgroundTransparency = 1
filaManual.Size = UDim2.new(1, 0, 0, 30)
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
txtManual.TextSize = 12
txtManual.ClearTextOnFocus = false
txtManual.TextXAlignment = Enum.TextXAlignment.Left
txtManual.Parent = filaManual
Instance.new("UICorner", txtManual).CornerRadius = UDim.new(0, 4)

local btnManualOK = Instance.new("TextButton")
btnManualOK.Size = UDim2.new(0, 70, 1, 0)
btnManualOK.Position = UDim2.new(1, -70, 0, 0)
btnManualOK.Text = "✓ OK"
btnManualOK.Font = Enum.Font.GothamBold
btnManualOK.TextSize = 11
btnManualOK.ZIndex = 3
btnManualOK.Parent = filaManual
estilizarBoton(btnManualOK)

local btnSeleccionarCercano, btnToggleLista = filaDosBotones(3, 32, "🔍 Cercano", "📋 Lista", 10)

-- ☑️ SELECCIÓN MÚLTIPLE (va antes del botón Activar)
local btnSeleccionMultiple = Instance.new("TextButton")
btnSeleccionMultiple.Size = UDim2.new(1, 0, 0, 34)
btnSeleccionMultiple.LayoutOrder = 4
btnSeleccionMultiple.Text = "☑️ SELECCIÓN MÚLTIPLE: OFF"
btnSeleccionMultiple.Font = Enum.Font.GothamBold
btnSeleccionMultiple.TextSize = 12
btnSeleccionMultiple.ZIndex = 3
btnSeleccionMultiple.Parent = content
estilizarBoton(btnSeleccionMultiple)

-- ▶️ FILA DOBLE: ACTIVAR (TP visual) + TP -500
local btnToggle, btnTPGuardar = filaDosBotones(5, 34, "✅ ACTIVAR", "💾 TP -500", 11)

-- 🎯 TOGGLE DEL BOTÓN FLOTANTE (al activarse aparece un botón pequeño que hace el mismo TP -500)
local btnFlotanteToggle = Instance.new("TextButton")
btnFlotanteToggle.Size = UDim2.new(1, 0, 0, 34)
btnFlotanteToggle.LayoutOrder = 6
btnFlotanteToggle.Text = "🎯 FLOTANTE TP: OFF"
btnFlotanteToggle.Font = Enum.Font.GothamBold
btnFlotanteToggle.TextSize = 12
btnFlotanteToggle.ZIndex = 3
btnFlotanteToggle.Parent = content
estilizarBoton(btnFlotanteToggle)

-- 📍 CHECKPOINT (fila doble: encender / apagar y destruir el checkpoint)
local btnCPOn, btnCPOff = filaDosBotones(7, 34, "📍 CP ON", "📍 CP OFF", 10)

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
gripResize.Size = UDim2.new(0, 18, 0, 18)
gripResize.Position = UDim2.new(1, -18, 1, -18)
gripResize.BackgroundColor3 = Color3.fromRGB(90, 90, 90)
gripResize.BackgroundTransparency = 0.4
gripResize.Text = "◢"
gripResize.TextColor3 = Color3.fromRGB(255, 255, 255)
gripResize.Font = Enum.Font.GothamBold
gripResize.TextSize = 12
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
        framePrincipal:SetAttribute("AltoOriginal", nuevoAlto - 22)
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
btnFlotante.Size = UDim2.new(0, 52, 0, 52)
btnFlotante.Position = UDim2.new(0.78, 0, 0.5, 0)
btnFlotante.BackgroundColor3 = BTN_AQUA_ACTIVA
btnFlotante.BackgroundTransparency = 0
btnFlotante.AutoButtonColor = true
btnFlotante.Text = "⬇️"
btnFlotante.TextColor3 = Color3.fromRGB(15, 15, 15)
btnFlotante.Font = Enum.Font.GothamBold
btnFlotante.TextSize = 18
btnFlotante.Active = true
btnFlotante.Draggable = false -- arrastre manual con detección de toque vs clic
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
btnMin.MouseButton1Click:Connect(function()
    minimizado = not minimizado
    local ancho = framePrincipal:GetAttribute("AnchoOriginal")
    local alto = framePrincipal:GetAttribute("AltoOriginal")
    if minimizado then
        content.Visible = false
        btnFlotante.Visible = false
        gripResize.Visible = false
        letraA.Visible = false
        framePrincipal.Size = UDim2.new(0, ancho, 0, 22)
        btnMin.Text = "+"
    else
        content.Visible = true
        if flotanteActivo then btnFlotante.Visible = true end
        gripResize.Visible = true
        letraA.Visible = true
        framePrincipal.Size = UDim2.new(0, ancho, 0, alto + 22)
        btnMin.Text = "-"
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
        playerEntry.Size = UDim2.new(1, 0, 0, 38)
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
        nameLabel.TextSize = 13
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
    scrollingFrame.CanvasSize = UDim2.new(0, 0, 0, #listaJugadores * 44)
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

-- Arrastre manual: solo hace TP -500 si fue un toque sin mover el botón
btnFlotante.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        flotPresionado = true
        flotArrastrando = false
        flotPosInicio = Vector2.new(input.Position.X, input.Position.Y)
        local parentAbs = btnFlotante.Parent.AbsolutePosition
        flotBtnInicio = btnFlotante.AbsolutePosition - parentAbs
    end
end)

btnFlotante.InputChanged:Connect(function(input)
    if not flotPresionado then return end
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        local delta = Vector2.new(input.Position.X, input.Position.Y) - flotPosInicio
        if delta.Magnitude > FLOT_UMBRAL then flotArrastrando = true end
        if flotArrastrando then
            btnFlotante.Position = UDim2.new(0, flotBtnInicio.X + delta.X, 0, flotBtnInicio.Y + delta.Y)
        end
    end
end)

btnFlotante.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        if flotPresionado and not flotArrastrando then
            guardarYTeletransportar()
        end
        flotPresionado = false
        flotArrastrando = false
    end
end)

-- ==================================================
-- 📍 CHECKPOINT: lugar fijo con suelo real (raycast) y regreso seguro al revivir
-- ==================================================
local checkpointEnabled = false
local checkpointGroup = nil
local pivotPart = nil
local checkpointX, checkpointZ, checkpointY = 0, 0, 0

local rayCP = RaycastParams.new()
rayCP.FilterType = Enum.RaycastFilterType.Exclude

-- Busca el suelo real bajo el punto para no reaparecer en el vacío
local function groundYAt(x, z, yAprox)
    local filtro = { LocalPlayer.Character }
    if checkpointGroup then table.insert(filtro, checkpointGroup) end
    rayCP.FilterDescendantsInstances = filtro
    local origen = Vector3.new(x, yAprox + 12, z)
    local resultado = workspace:Raycast(origen, Vector3.new(0, -80, 0), rayCP)
    if resultado then return resultado.Position.Y end
    return yAprox
end

local function crearCheckpoint()
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hip = (hum and hum.HipHeight) or 0
    if checkpointGroup then checkpointGroup:Destroy() end
    checkpointX = hrp.Position.X
    checkpointZ = hrp.Position.Z
    checkpointY = groundYAt(checkpointX, checkpointZ, hrp.Position.Y - hip - 1)
    checkpointGroup = Instance.new("Model")
    checkpointGroup.Name = "TrianguloEquilatero_Checkpoint"
    pivotPart = Instance.new("Part")
    pivotPart.Size = Vector3.new(0.1, 0.1, 0.1)
    pivotPart.Anchored = true
    pivotPart.CanCollide = false
    pivotPart.Transparency = 1
    pivotPart.Position = Vector3.new(checkpointX, checkpointY, checkpointZ)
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
    end
    checkpointGroup.Parent = workspace
    return true
end

local function actualizarCheckpoint()
    if not (checkpointEnabled and checkpointGroup and pivotPart) then return end
    checkpointY = groundYAt(checkpointX, checkpointZ, checkpointY)
    local posCentral = Vector3.new(checkpointX, checkpointY, checkpointZ)
    pivotPart.Position = posCentral
    local indice = 0
    for _, parte in ipairs(checkpointGroup:GetChildren()) do
        if parte:IsA("WedgePart") then
            parte.CFrame = CFrame.new(posCentral) * CFrame.Angles(0, math.rad(indice * 120), 0)
            indice = indice + 1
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
        statusLabel.Text = "📍 Checkpoint activo (fijo en el suelo)"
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
    btnCPOn.Text = "📍 CP ON"
    bordeActivo(btnCPOn, false)
    btnCPOff.Text = "📍 CP OFF"
    bordeActivo(btnCPOff, true)
    statusLabel.Text = "📍 Checkpoint apagado"
    statusLabel.TextColor3 = COLOR_TEXTO
end)

-- Regreso seguro al revivir: reintenta unos frames hasta colocarte sobre el suelo del CP
LocalPlayer.CharacterAdded:Connect(function(newChar)
    if not checkpointEnabled then return end
    task.spawn(function()
        local newHRP = newChar:WaitForChild("HumanoidRootPart", 5)
        if not newHRP then return end
        for _ = 1, 12 do
            task.wait(0.1)
            if not newHRP.Parent then return end
            checkpointY = groundYAt(checkpointX, checkpointZ, checkpointY)
            newHRP.CFrame = CFrame.new(checkpointX, checkpointY + 3, checkpointZ)
            newHRP.AssemblyLinearVelocity = Vector3.zero
        end
    end)
end)

local function onCharacterAdded(character)
    character:WaitForChild("Humanoid").Died:Connect(function()
        task.wait(0.5)
        if lastPosition and not checkpointEnabled then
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
        areaLista.Size = UDim2.new(1, 0, 0, 245)
        framePrincipal.Size = UDim2.new(0, ancho, 0, altoBase + 22 + 245)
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

print("✅ AA.toki v34 cargado correctamente (checkpoint fijo con suelo + flotante TP -500)")