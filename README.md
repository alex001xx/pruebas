-- ==================================================
-- 📋 AA.toki | v37 (resize libre + hitbox + i18n + lista blanca UserId)
--    Sin pestañas, sin autopisar, sin agarre.
--    Idioma automático según región/cuenta: ES / EN / PT-BR
-- ==================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- ==================================================
-- 🔐 LISTA BLANCA: solo estos UserId pueden usar la GUI
-- ==================================================
local PERMITIDOS = {
    [9464001277] = true,
    [8717732423] = true,
    [8861143311] = true,
    [4897228527] = true,
}
local PERMITIR_EN_STUDIO = true -- true = no te expulsa al probar en Roblox Studio

local function expulsar(plr, razon)
    razon = razon or "🔒 No autorizado para usar (por Toki)"
    pcall(function() plr:Kick(razon) end)                 -- funciona si corre en el servidor
    if type(Kick) == "function" then pcall(Kick, plr) end -- compatible con entornos de ejecución
end

-- Vigila a todos los jugadores (presentes y futuros)
local function vigilarAccesos()
    for _, plr in ipairs(Players:GetPlayers()) do
        if not PERMITIDOS[plr.UserId] then
            task.delay(1, function() expulsar(plr) end)
        end
    end
end
Players.PlayerAdded:Connect(function(plr)
    task.wait(1)
    if not PERMITIDOS[plr.UserId] then expulsar(plr) end
end)
vigilarAccesos()

-- El propio ejecutor: si su ID no está permitido, no se crea la GUI y se expulsa
local enStudio = PERMITIR_EN_STUDIO and RunService:IsStudio()
if not PERMITIDOS[LocalPlayer.UserId] and not enStudio then
    expulsar(LocalPlayer)
    return -- detiene el script por completo; la GUI nunca se muestra
end

-- ==================================================
-- 🌍 TRADUCCIONES (auto por LocalPlayer.LocaleId)
-- ==================================================
local LOCALES = {
    -- 🇪🇸 ESPAÑOL (idioma original / fallback)
    es = {
        status_off     = "Status: Off | Objetivo: Ninguno",
        placeholder    = "Usuario o apodo...",
        ok             = "✓ OK",
        nearby         = "🔍 Cercano",
        list           = "📋 Lista",
        list_close     = "📋 Cerrar",
        activate       = "✅ ACTIVAR",
        deactivate     = "❌ DESACTIVAR",
        mult_off       = "☑️ SELECCIÓN MÚLTIPLE: OFF",
        mult_on        = "☑️ MÚLTIPLE: ON (%d)",
        tp             = "💾 TP -500",
        death          = "💀 DEATH 0.8s",
        death_on       = "⚡ DEATH 0.8s",
        abrazo         = "🎯 ABRAZO BUG",
        stop           = "🛑 DETENER",
        you            = "  • TÚ",
        check          = "✓ ",
        target         = "Objetivo: %s",
        target_full    = "Objetivo: %s (%s)",
        added_total    = "✓ Añadido: %s  (total %d)",
        removed_total  = "➖ Quitado: %s  (total %d)",
        not_found      = "❌ No se encontró: %s",
        reselected     = "🔄 Re-seleccionado: %s",
        readded        = "🔄 Re-añadido: %s (total %d)",
        left_waiting   = "⏳ %s salió — esperando reconexión...",
        added_nearby   = "✓ Añadido cercano: %s  (total %d)",
        removed_nearby = "➖ Quitado: %s  (total %d)",
        no_player      = "No se encontró jugador",
        tp_on_multi    = "✅ TP visual ON x%d",
        tp_on_target   = "✅ Activo | Objetivo: %s",
        pick_first     = "¡Selecciona un jugador primero!",
        off_target     = "Status: Off | Objetivo: %s",
        no_character   = "❌ Sin personaje",
        ready          = "Status: Listo",
        pos_saved      = "✅ Posición guardada!",
        tp_done        = "✅ ¡TP -500!",
        locked         = "Fijado: %s",
        no_nearby      = "❌ Nadie cerca",
        mult_hint      = "☑️ Modo múltiple ON — toca jugadores en la lista",
        hit_sep        = "── 🖤 HITBOX EXPANDER (100K) ──",
        hit_off        = "HITBOX: OFF",
        hit_on_multi   = "HITBOX ON x%d",
        hit_on_target  = "HITBOX ON: %s",
        hit_on_none    = "HITBOX ON: sin objetivo",
        hit_select_multi = "SELECCIONA A ALGUIEN",
        hit_no_avatar  = "AVATAR NO ENCONTRADO",
    },
    -- 🇬🇧 ENGLISH
    en = {
        status_off     = "Status: Off | Target: None",
        placeholder    = "Username or nickname...",
        ok             = "✓ OK",
        nearby         = "🔍 Nearby",
        list           = "📋 List",
        list_close     = "📋 Close",
        activate       = "✅ ENABLE",
        deactivate     = "❌ DISABLE",
        mult_off       = "☑️ MULTI SELECT: OFF",
        mult_on        = "☑️ MULTI: ON (%d)",
        tp             = "💾 TP -500",
        death          = "💀 DEATH 0.8s",
        death_on       = "⚡ DEATH 0.8s",
        abrazo         = "🎯 HUG BUG",
        stop           = "🛑 STOP",
        you            = "  • YOU",
        check          = "✓ ",
        target         = "Target: %s",
        target_full    = "Target: %s (%s)",
        added_total    = "✓ Added: %s  (total %d)",
        removed_total  = "➖ Removed: %s  (total %d)",
        not_found      = "❌ Not found: %s",
        reselected     = "🔄 Re-selected: %s",
        readded        = "🔄 Re-added: %s (total %d)",
        left_waiting   = "⏳ %s left — waiting to rejoin...",
        added_nearby   = "✓ Added nearby: %s  (total %d)",
        removed_nearby = "➖ Removed nearby: %s  (total %d)",
        no_player      = "No player found",
        tp_on_multi    = "✅ Visual TP ON x%d",
        tp_on_target   = "✅ Active | Target: %s",
        pick_first     = "Select a player first!",
        off_target     = "Status: Off | Target: %s",
        no_character   = "❌ No character",
        ready          = "Status: Ready",
        pos_saved      = "✅ Position saved!",
        tp_done        = "✅ TP -500!",
        locked         = "Locked on: %s",
        no_nearby      = "❌ No one nearby",
        mult_hint      = "☑️ Multi ON — tap players in the list",
        hit_sep        = "── 🖤 HITBOX EXPANDER (100K) ──",
        hit_off        = "HITBOX: OFF",
        hit_on_multi   = "HITBOX ON x%d",
        hit_on_target  = "HITBOX ON: %s",
        hit_on_none    = "HITBOX ON: no target",
        hit_select_multi = "SELECT SOMEONE",
        hit_no_avatar  = "AVATAR NOT FOUND",
    },
    -- 🇧🇷 PORTUGUÊS (BR)
    pt = {
        status_off     = "Status: Off | Alvo: Nenhum",
        placeholder    = "Usuário ou apelido...",
        ok             = "✓ OK",
        nearby         = "🔍 Próximo",
        list           = "📋 Lista",
        list_close     = "📋 Fechar",
        activate       = "✅ ATIVAR",
        deactivate     = "❌ DESATIVAR",
        mult_off       = "☑️ SELEÇÃO MÚLTIPLA: OFF",
        mult_on        = "☑️ MÚLTIPLA: ON (%d)",
        tp             = "💾 TP -500",
        death          = "💀 DEATH 0.8s",
        death_on       = "⚡ DEATH 0.8s",
        abrazo         = "🎯 ABRAÇO BUG",
        stop           = "🛑 PARAR",
        you            = "  • VOCÊ",
        check          = "✓ ",
        target         = "Alvo: %s",
        target_full    = "Alvo: %s (%s)",
        added_total    = "✓ Adicionado: %s  (total %d)",
        removed_total  = "➖ Removido: %s  (total %d)",
        not_found      = "❌ Não encontrado: %s",
        reselected     = "🔄 Re-selecionado: %s",
        readded        = "🔄 Re-adicionado: %s (total %d)",
        left_waiting   = "⏳ %s saiu — aguardando retorno...",
        added_nearby   = "✓ Adicionado próximo: %s  (total %d)",
        removed_nearby = "➖ Removido próximo: %s  (total %d)",
        no_player      = "Nenhum jogador encontrado",
        tp_on_multi    = "✅ TP visual ON x%d",
        tp_on_target   = "✅ Ativo | Alvo: %s",
        pick_first     = "Selecione um jogador primeiro!",
        off_target     = "Status: Off | Alvo: %s",
        no_character   = "❌ Sem personagem",
        ready          = "Status: Pronto",
        pos_saved      = "✅ Posição salva!",
        tp_done        = "✅ TP -500!",
        locked         = "Focado: %s",
        no_nearby      = "❌ Ninguém por perto",
        mult_hint      = "☑️ Múltipla ON — toque nos jogadores da lista",
        hit_sep        = "── 🖤 HITBOX EXPANDER (100K) ──",
        hit_off        = "HITBOX: OFF",
        hit_on_multi   = "HITBOX ON x%d",
        hit_on_target  = "HITBOX ON: %s",
        hit_on_none    = "HITBOX ON: sem alvo",
        hit_select_multi = "SELECIONE ALGUÉM",
        hit_no_avatar  = "AVATAR NÃO ENCONTRADO",
    },
}

local function detectarIdioma()
    local raw = tostring(LocalPlayer.LocaleId or ""):lower()
    local primaria = raw:match("^([a-z]+)")
    if primaria and LOCALES[primaria] then
        return primaria
    end
    return "es" -- fallback: español si el idioma no está soportado
end

local lang = detectarIdioma()
local T = LOCALES[lang]

-- L("clave", ...) -> texto traducido con formato (%s / %d)
local function L(key, ...)
    local s = T[key] or LOCALES.es[key] or LOCALES.en[key] or key
    if select("#", ...) > 0 then
        local ok, fmt = pcall(string.format, s, ...)
        if ok then s = fmt end
    end
    return s
end

-- ==================================================
-- COLORES Y CONSTANTES DE LA GUI (compacta)
-- ==================================================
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
local TAMANO_HITBOX = 100000
local ANCHO_BASE = 270
local ALTO_BASE = 220 -- fallback sólo; el alto real lo ajusta el contenido
local MIN_ANCHO = 95
local MIN_ALTO_FRAME = 36
local ALTO_LISTA_ABIERTA = 180
local ID_FONDO = "rbxassetid://79902517665758"

-- Barra de título (22px). Sin barra de pestañas.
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
framePrincipal.Size = UDim2.new(0, ANCHO_BASE, 0, ALTO_SUPERIOR + 140) -- provisional; se ajusta solo
framePrincipal.Position = UDim2.new(0.02, 0, 0.15, 0)
framePrincipal.Active = true
framePrincipal.Draggable = true
framePrincipal.ClipsDescendants = true
framePrincipal:SetAttribute("AnchoOriginal", ANCHO_BASE)
framePrincipal:SetAttribute("AltoOriginal", 140)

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

-- ==================================================
-- CONTENIDO (scroll) — alto controlado por el canvas
-- ==================================================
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
pad.PaddingTop = UDim.new(0, 4)
pad.PaddingBottom = UDim.new(0, 6)
pad.PaddingLeft = UDim.new(0, 5)
pad.PaddingRight = UDim.new(0, 5)
pad.Parent = content

local layout = Instance.new("UIListLayout")
layout.FillDirection = Enum.FillDirection.Vertical
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Padding = UDim.new(0, 4)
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

local function separador(orden, texto)
    local s = Instance.new("TextLabel")
    s.BackgroundTransparency = 1
    s.Size = UDim2.new(1, 0, 0, 12)
    s.LayoutOrder = orden
    s.Text = texto
    s.TextColor3 = Color3.fromRGB(230, 230, 230)
    s.Font = Enum.Font.GothamBold
    s.TextSize = 9
    s.Parent = content
    return s
end

local statusLabel = Instance.new("TextLabel")
statusLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
statusLabel.BackgroundTransparency = 0.5
statusLabel.Size = UDim2.new(1, 0, 0, 18)
statusLabel.LayoutOrder = 1
statusLabel.Text = L("status_off")
statusLabel.TextColor3 = COLOR_TEXTO
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 9
statusLabel.Parent = content

local filaManual = Instance.new("Frame")
filaManual.BackgroundTransparency = 1
filaManual.Size = UDim2.new(1, 0, 0, 24)
filaManual.LayoutOrder = 2
filaManual.Parent = content

local txtManual = Instance.new("TextBox")
txtManual.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
txtManual.BackgroundTransparency = 0.3
txtManual.Size = UDim2.new(1, -58, 1, 0)
txtManual.Position = UDim2.new(0, 0, 0, 0)
txtManual.Text = ""
txtManual.PlaceholderText = L("placeholder")
txtManual.PlaceholderColor3 = Color3.fromRGB(140, 140, 140)
txtManual.TextColor3 = COLOR_TEXTO
txtManual.Font = Enum.Font.Gotham
txtManual.TextSize = 10
txtManual.ClearTextOnFocus = false
txtManual.TextXAlignment = Enum.TextXAlignment.Left
txtManual.Parent = filaManual
Instance.new("UICorner", txtManual).CornerRadius = UDim.new(0, 4)

local btnManualOK = Instance.new("TextButton")
btnManualOK.Size = UDim2.new(0, 54, 1, 0)
btnManualOK.Position = UDim2.new(1, -54, 0, 0)
btnManualOK.Text = L("ok")
btnManualOK.Font = Enum.Font.GothamBold
btnManualOK.TextSize = 9
btnManualOK.ZIndex = 3
btnManualOK.Parent = filaManual
estilizarBoton(btnManualOK)

local btnSeleccionarCercano, btnToggleLista = filaDosBotones(3, 26, L("nearby"), L("list"), 9)

local btnToggle = Instance.new("TextButton")
btnToggle.Size = UDim2.new(1, 0, 0, 28)
btnToggle.LayoutOrder = 4
btnToggle.Text = L("activate")
btnToggle.Font = Enum.Font.GothamBold
btnToggle.TextSize = 11
btnToggle.ZIndex = 3
btnToggle.Parent = content
estilizarBoton(btnToggle)

-- 🖤 HITBOX EXPANDER (100K)
separador(5, L("hit_sep"))
local hitboxToggle = Instance.new("TextButton")
hitboxToggle.Size = UDim2.new(1, 0, 0, 26)
hitboxToggle.LayoutOrder = 6
hitboxToggle.Text = L("hit_off")
hitboxToggle.Font = Enum.Font.GothamBold
hitboxToggle.TextSize = 10
hitboxToggle.ZIndex = 3
hitboxToggle.Parent = content
estilizarBoton(hitboxToggle)

-- ☑️ SELECCIÓN MÚLTIPLE
local btnSeleccionMultiple = Instance.new("TextButton")
btnSeleccionMultiple.Size = UDim2.new(1, 0, 0, 26)
btnSeleccionMultiple.LayoutOrder = 7
btnSeleccionMultiple.Text = L("mult_off")
btnSeleccionMultiple.Font = Enum.Font.GothamBold
btnSeleccionMultiple.TextSize = 10
btnSeleccionMultiple.ZIndex = 3
btnSeleccionMultiple.Parent = content
estilizarBoton(btnSeleccionMultiple)

local btnTPGuardar, btnDeath = filaDosBotones(8, 26, L("tp"), L("death"), 9)

local btnAbrazo = Instance.new("TextButton")
btnAbrazo.Size = UDim2.new(1, 0, 0, 26)
btnAbrazo.LayoutOrder = 9
btnAbrazo.Text = L("abrazo")
btnAbrazo.Font = Enum.Font.GothamBold
btnAbrazo.TextSize = 10
btnAbrazo.ZIndex = 3
btnAbrazo.Parent = content
estilizarBoton(btnAbrazo)

local areaLista = Instance.new("Frame")
areaLista.Name = "AreaLista"
areaLista.Size = UDim2.new(1, 0, 0, 0)
areaLista.LayoutOrder = 10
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
uiListLayout.Padding = UDim.new(0, 4)
uiListLayout.Parent = scrollingFrame

-- ==================================================
-- ESTADO GENERAL (declarado antes de las funciones que lo usan)
-- ==================================================
local jugadorSeleccionado = nil
local teleportEnabled = false
local listaAbierta = false
local originalPositions = {}
local lastPosition = nil
local minimizado = false
local redimensionando = false -- bloquea el auto-ajuste mientras se arrastra el ◢

-- 🎯 ABRAZO BUG
local autoMode = false
local targetSaved = nil

local deathActivo = false
local deathConnection = nil
local deathTimerTask = nil

local hitboxActivo = false
local hitboxConexion = nil
local hitboxOriginalSize = {}

local entradasLista = {}

-- ☑️ SELECCIÓN MÚLTIPLE: estado
local seleccionMultipleActiva = false
local seleccionados = {} -- [Player] = true

-- 🔄 AUTO RECONEXIÓN: si un objetivo sale del servidor y vuelve a entrar,
-- se vuelve a seleccionar automáticamente (por nombre de usuario).
local pendingSingleName = nil -- nombre del objetivo único que salió
local reconexionPendienteMulti = {} -- [nombre] = true, para selección múltiple
local UMBRAL_ARRASTRE = 10 -- píxeles; por debajo se considera clic/toca, por encima scroll

-- ==================================================
-- 📐 AJUSTE AUTOMÁTICO: el marco "abraza" los botones
-- ==================================================
local function ajustarAltura()
    if minimizado or redimensionando then return end
    local altoContenido = math.ceil(content.AbsoluteCanvasSize.Y)
    if altoContenido <= 0 then return end
    local ancho = framePrincipal.Size.X.Offset
    framePrincipal.Size = UDim2.new(0, ancho, 0, ALTO_SUPERIOR + altoContenido)
    framePrincipal:SetAttribute("AnchoOriginal", ancho)
    framePrincipal:SetAttribute("AltoOriginal", altoContenido)
end

layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    task.defer(ajustarAltura)
end)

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
-- 💀 CACHÉ DE REMOTES (solo DEATH)
-- ==================================================
local EXCLUIR_DEATH = {"stomp","pisar","pisada","step","stepped","suelo","floor","tile","baldosa","footstep"}
local function debeExcluirDeath(nombre)
    local n = string.lower(nombre)
    for _, palabra in ipairs(EXCLUIR_DEATH) do
        if string.find(n, palabra) then return true end
    end
    return false
end

local cachedDeathRemotes = {}

local function escanearRemotes()
    local tDeath = {}
    for _, desc in ipairs(ReplicatedStorage:GetDescendants()) do
        if desc:IsA("RemoteEvent") and not debeExcluirDeath(desc.Name) then
            table.insert(tDeath, desc)
        end
    end
    cachedDeathRemotes = tDeath
end

escanearRemotes()
task.spawn(function()
    while true do
        task.wait(2)
        local tDeath = {}
        for _, desc in ipairs(ReplicatedStorage:GetDescendants()) do
            if desc:IsA("RemoteEvent") and not debeExcluirDeath(desc.Name) then
                table.insert(tDeath, desc)
            end
        end
        cachedDeathRemotes = tDeath
    end
end)

-- ==================================================
-- 💀 DEATH = 0.8s POR CLIC
-- ==================================================
local function apagarDeath()
    deathActivo = false
    if deathConnection then deathConnection:Disconnect(); deathConnection = nil end
    deathTimerTask = nil
    btnDeath.Text = L("death")
    bordeActivo(btnDeath, false)
end

btnDeath.MouseButton1Click:Connect(function()
    if deathConnection then deathConnection:Disconnect(); deathConnection = nil end
    if deathTimerTask then task.cancel(deathTimerTask); deathTimerTask = nil end
    deathActivo = true
    btnDeath.Text = L("death_on")
    bordeActivo(btnDeath, true)
    deathConnection = RunService.Heartbeat:Connect(function()
        if not deathActivo then return end
        local char = LocalPlayer.Character
        local remotes = cachedDeathRemotes
        for i = 1, #remotes do
            local r = remotes[i]
            if r.Parent then pcall(function() r:FireServer(char, math.huge) end) end
        end
    end)
    deathTimerTask = task.delay(0.8, apagarDeath)
end)

-- ==================================================
-- 🖱️ ESTADO DE BOTONES
-- ==================================================
local function actualizarBotonToggle()
    if teleportEnabled then
        bordeActivo(btnToggle, true)
        btnToggle.Text = L("deactivate")
    else
        bordeActivo(btnToggle, false)
        btnToggle.Text = L("activate")
    end
end

local function actualizarBotonSeleccionMultiple()
    if seleccionMultipleActiva then
        bordeActivo(btnSeleccionMultiple, true)
        btnSeleccionMultiple.Text = L("mult_on", contarSeleccionados())
    else
        bordeActivo(btnSeleccionMultiple, false)
        btnSeleccionMultiple.Text = L("mult_off")
    end
end

local function actualizarBotonHitbox()
    if hitboxActivo then
        bordeActivo(hitboxToggle, true)
        if seleccionMultipleActiva then
            hitboxToggle.Text = L("hit_on_multi", contarSeleccionados())
        else
            hitboxToggle.Text = jugadorSeleccionado and L("hit_on_target", jugadorSeleccionado.Name:sub(1, 10)) or L("hit_on_none")
        end
    else
        bordeActivo(hitboxToggle, false)
        hitboxToggle.Text = L("hit_off")
    end
end

-- ==================================================
-- 🖤 HITBOX EXPANDER (100K, soporta selección múltiple)
-- ==================================================
local function expandirHitbox()
    iterarObjetivos(function(objetivo)
        if objetivo and objetivo.Character and objetivo.Character:FindFirstChild("HumanoidRootPart") then
            local hrp = objetivo.Character.HumanoidRootPart
            if not hitboxOriginalSize[objetivo] then hitboxOriginalSize[objetivo] = hrp.Size end
            hrp.Size = Vector3.new(TAMANO_HITBOX, TAMANO_HITBOX, TAMANO_HITBOX)
            hrp.Transparency = 1
            hrp.CanCollide = false
        end
    end)
end

local function restaurarHitbox(plr)
    if plr and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = plr.Character.HumanoidRootPart
        hrp.Size = hitboxOriginalSize[plr] or Vector3.new(2, 2, 1)
        hrp.Transparency = 1
        hrp.CanCollide = false
    end
end

local function restaurarTodosHitbox()
    for plr in pairs(hitboxOriginalSize) do restaurarHitbox(plr) end
    hitboxOriginalSize = {}
end

hitboxToggle.MouseButton1Click:Connect(function()
    hitboxActivo = not hitboxActivo
    if hitboxActivo then
        if not hayObjetivosActivos() then
            hitboxActivo = false
            hitboxToggle.Text = seleccionMultipleActiva and L("hit_select_multi") or L("hit_no_avatar")
            task.wait(1.2)
            actualizarBotonHitbox()
            return
        end
        actualizarBotonHitbox()
        hitboxConexion = RunService.RenderStepped:Connect(expandirHitbox)
    else
        actualizarBotonHitbox()
        if hitboxConexion then hitboxConexion:Disconnect(); hitboxConexion = nil end
        restaurarTodosHitbox()
    end
end)

-- ==================================================
-- 🎯 OBJETIVO COMPARTIDO
-- ==================================================
local actualizarListaJugadores

local function refrescarColoresLista()
    for plr, entry in pairs(entradasLista) do
        if entry and entry.Parent then
            local nameLabel = entry:FindFirstChildOfClass("TextLabel")
            local baseTexto = plr.DisplayName .. " (@" .. plr.Name .. ")" .. (plr == LocalPlayer and L("you") or "")
            if seleccionMultipleActiva and seleccionados[plr] then
                entry.BackgroundColor3 = COLOR_MULTI
                if nameLabel then nameLabel.Text = L("check") .. baseTexto end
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
    local anterior = jugadorSeleccionado
    jugadorSeleccionado = plr
    pendingSingleName = nil -- el usuario cambió/quitó el objetivo, cancelar reconexión automática
    if hitboxActivo and anterior and anterior ~= plr and hitboxOriginalSize[anterior] then
        restaurarHitbox(anterior)
        hitboxOriginalSize[anterior] = nil
    end
    refrescarColoresLista()
    actualizarBotonHitbox()
    if plr then
        statusLabel.Text = L("target", plr.Name)
        statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
    else
        statusLabel.Text = L("status_off")
        statusLabel.TextColor3 = COLOR_TEXTO
    end
end

-- ☑️ Alternar un jugador dentro/fuera del set de selección múltiple
local function alternarSeleccionMultiple(plr)
    if plr == LocalPlayer then return end -- no te seleccionas a ti mismo
    if seleccionados[plr] then
        seleccionados[plr] = nil
        -- Si el hitbox está activo, restaurar a este jugador
        if hitboxActivo and hitboxOriginalSize[plr] then
            restaurarHitbox(plr)
            hitboxOriginalSize[plr] = nil
        end
    else
        seleccionados[plr] = true
    end
    refrescarColoresLista()
    actualizarBotonSeleccionMultiple()
    actualizarBotonHitbox()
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
        nameLabel.Text = plr.DisplayName .. " (@" .. plr.Name .. ")" .. (plr == LocalPlayer and L("you") or "")
        nameLabel.TextColor3 = COLOR_TEXTO
        nameLabel.Font = Enum.Font.GothamSemibold
        nameLabel.TextSize = 11
        nameLabel.TextXAlignment = Enum.TextXAlignment.Left
        nameLabel.Parent = playerEntry
        -- 🖱️ Detección CLIC vs SCROLL: sólo selecciona al SOLTAR y si no hubo arrastre.
        local pressStart = nil
        playerEntry.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                pressStart = Vector2.new(input.Position.X, input.Position.Y)
            end
        end)
        playerEntry.InputChanged:Connect(function(input)
            if pressStart and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType.Touch) then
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
    scrollingFrame.CanvasSize = UDim2.new(0, 0, 0, #listaJugadores * 34)
end

Players.PlayerAdded:Connect(function(plr)
    actualizarListaJugadores()
    -- 🔄 Si este jugador salió estando seleccionado y vuelve a entrar, re-seleccionarlo
    if pendingSingleName == plr.Name then
        pendingSingleName = nil
        establecerObjetivo(plr)
        statusLabel.Text = L("reselected", plr.Name)
        statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
    elseif reconexionPendienteMulti[plr.Name] then
        reconexionPendienteMulti[plr.Name] = nil
        if plr ~= LocalPlayer then
            seleccionados[plr] = true
            actualizarBotonSeleccionMultiple()
            refrescarColoresLista()
            statusLabel.Text = L("readded", plr.Name, contarSeleccionados())
            statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
        end
    end
end)

Players.PlayerRemoving:Connect(function(plr)
    hitboxOriginalSize[plr] = nil
    entradasLista[plr] = nil
    originalPositions[plr] = nil
    if plr == jugadorSeleccionado then
        -- 🔄 El objetivo único salió: marcar para re-seleccionar al volver (script sigue encendido)
        pendingSingleName = plr.Name
        jugadorSeleccionado = nil
        actualizarListaJugadores()
        refrescarColoresLista()
        actualizarBotonSeleccionMultiple()
        actualizarBotonHitbox()
        statusLabel.Text = L("left_waiting", plr.Name)
        statusLabel.TextColor3 = Color3.fromRGB(255, 220, 120)
    else
        if seleccionados[plr] then
            reconexionPendienteMulti[plr.Name] = true
            seleccionados[plr] = nil
            actualizarBotonSeleccionMultiple()
            actualizarBotonHitbox()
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
            if seleccionados[encontrado] then
                statusLabel.Text = L("added_total", encontrado.Name, contarSeleccionados())
            else
                statusLabel.Text = L("removed_total", encontrado.Name, contarSeleccionados())
            end
            statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
        else
            establecerObjetivo(encontrado)
            statusLabel.Text = L("target_full", encontrado.Name, encontrado.DisplayName)
            statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
        end
    else
        statusLabel.Text = L("not_found", txtManual.Text)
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
        statusLabel.Text = L("mult_hint")
        statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
    else
        -- Al desactivar: restaura hitbox de los seleccionados y limpia el set
        for plr in pairs(seleccionados) do
            if hitboxActivo and hitboxOriginalSize[plr] then
                restaurarHitbox(plr)
                hitboxOriginalSize[plr] = nil
            end
        end
        seleccionados = {}
        reconexionPendienteMulti = {}
        bordeActivo(btnSeleccionMultiple, false)
        statusLabel.Text = L("ready")
        statusLabel.TextColor3 = COLOR_TEXTO
    end
    actualizarBotonSeleccionMultiple()
    actualizarBotonHitbox()
    refrescarColoresLista()
end)

-- ==================================================
-- 💾 TP -500
-- ==================================================
local function guardarYTeletransportar()
    local character = LocalPlayer.Character
    if not character or not character:FindFirstChild("HumanoidRootPart") then
        statusLabel.Text = L("no_character")
        task.delay(1.5, function() statusLabel.Text = L("ready") end)
        return
    end
    lastPosition = character.HumanoidRootPart.Position
    statusLabel.Text = L("pos_saved")
    task.wait(0.3)
    character:PivotTo(CFrame.new(lastPosition + Vector3.new(0, DISTANCIA_TP_GUARDADO, 0)))
    statusLabel.Text = L("tp_done")
    task.delay(1.2, function() statusLabel.Text = L("ready") end)
end

btnTPGuardar.MouseButton1Click:Connect(guardarYTeletransportar)

local function onCharacterAdded(character)
    character:WaitForChild("Humanoid").Died:Connect(function()
        task.wait(0.5)
        if lastPosition then
            local hrp = character:WaitForChild("HumanoidRootPart", 10)
            if hrp then character:PivotTo(CFrame.new(lastPosition)) end
        end
    end)
end
LocalPlayer.CharacterAdded:Connect(onCharacterAdded)
if LocalPlayer.Character then onCharacterAdded(LocalPlayer.Character) end

-- ==================================================
-- 🎯 ABRAZO BUG
-- ==================================================
local function KillTarget(target)
    if not target or not target.Character then return end
    local tchar = target.Character
    local troot = tchar:FindFirstChild("HumanoidRootPart")
    local thum = tchar:FindFirstChildOfClass("Humanoid")
    local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    if not troot or not thum or not root then return end

    -- Daño total
    thum.Health = 0
    thum:TakeDamage(999999)
    thum:BreakJoints()
    thum.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None

    -- Noclip temporal (tu personaje)
    local noclip = RunService.Stepped:Connect(function()
        local c = LocalPlayer.Character
        if c then
            for _, p in pairs(c:GetDescendants()) do
                if p:IsA("BasePart") then p.CanCollide = false end
            end
        end
    end)

    -- Fuerza combinada (en TU personaje)
    local bv = Instance.new("BodyVelocity")
    bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
    bv.Velocity = Vector3.new(0, -25000, 0)
    bv.Parent = root

    local ba = Instance.new("BodyAngularVelocity")
    ba.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
    ba.AngularVelocity = Vector3.new(15000, 15000, 15000)
    ba.Parent = root

    -- Pegarse al objetivo (debajo) y lanzarse
    local dur = 1.5
    local ini = tick()
    while autoMode and tick() - ini < dur and troot.Parent do
        root.CFrame = troot.CFrame * CFrame.new(0, -2, 0)
        root.AssemblyLinearVelocity = Vector3.new(0, -30000, 0)
        task.wait()
    end

    -- Limpiar
    pcall(function() bv:Destroy() end)
    pcall(function() ba:Destroy() end)
    pcall(function() noclip:Disconnect() end)
end

btnAbrazo.MouseButton1Click:Connect(function()
    if not autoMode then
        local target = obtenerJugadorMasCercano()
        if not target then
            statusLabel.Text = L("no_nearby")
            task.delay(1.2, function() statusLabel.Text = L("ready") end)
            return
        end

        autoMode = true
        targetSaved = target
        statusLabel.Text = L("locked", target.Name)
        btnAbrazo.Text = L("stop")
        bordeActivo(btnAbrazo, true)

        task.spawn(function()
            while autoMode and task.wait(0.7) do
                if targetSaved and targetSaved.Character then
                    KillTarget(targetSaved)
                else
                    autoMode = false
                    break
                end
            end
            autoMode = false
            targetSaved = nil
            btnAbrazo.Text = L("abrazo")
            bordeActivo(btnAbrazo, false)
            statusLabel.Text = L("ready")
        end)
    else
        autoMode = false
        targetSaved = nil
        btnAbrazo.Text = L("abrazo")
        bordeActivo(btnAbrazo, false)
        statusLabel.Text = L("ready")
    end
end)

-- ==================================================
-- 🖱️ LISTA (el marco se ajusta solo al abrir/cerrar)
-- ==================================================
btnToggleLista.MouseButton1Click:Connect(function()
    listaAbierta = not listaAbierta
    if listaAbierta then
        areaLista.Size = UDim2.new(1, 0, 0, ALTO_LISTA_ABIERTA)
        btnToggleLista.Text = L("list_close")
        actualizarListaJugadores()
    else
        areaLista.Size = UDim2.new(1, 0, 0, 0)
        btnToggleLista.Text = L("list")
    end
end)

btnSeleccionarCercano.MouseButton1Click:Connect(function()
    local cercano = obtenerJugadorMasCercano()
    if cercano then
        if seleccionMultipleActiva then
            alternarSeleccionMultiple(cercano)
            if seleccionados[cercano] then
                statusLabel.Text = L("added_nearby", cercano.Name, contarSeleccionados())
            else
                statusLabel.Text = L("removed_nearby", cercano.Name, contarSeleccionados())
            end
            statusLabel.TextColor3 = Color3.fromRGB(180, 255, 230)
        else
            establecerObjetivo(cercano)
        end
    else
        establecerObjetivo(nil)
        statusLabel.Text = L("no_player")
        statusLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
    end
end)

btnToggle.MouseButton1Click:Connect(function()
    if teleportEnabled then
        teleportEnabled = false
        statusLabel.Text = jugadorSeleccionado and L("off_target", jugadorSeleccionado.Name) or L("status_off")
        statusLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
        restaurarPosicionOriginal()
    else
        if not hayObjetivosActivos() then
            statusLabel.Text = L("pick_first")
            statusLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
            return
        end
        teleportEnabled = true
        if seleccionMultipleActiva then
            statusLabel.Text = L("tp_on_multi", contarSeleccionados())
        else
            statusLabel.Text = L("tp_on_target", jugadorSeleccionado.Name)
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

-- ==================================================
-- 📐 REDIMENSIONAR + MINIMIZAR
-- ==================================================
local letraA = Instance.new("TextLabel")
letraA.Size = UDim2.new(1, -28, 0, 14)
letraA.Position = UDim2.new(0, 6, 1, -14)
letraA.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
letraA.BackgroundTransparency = 0.5
letraA.Text = "A"
letraA.TextColor3 = Color3.fromRGB(255, 255, 255)
letraA.Font = Enum.Font.GothamBold
letraA.TextSize = 11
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
gripResize.TextSize = 11
gripResize.Active = true
gripResize.ZIndex = 20
gripResize.Parent = framePrincipal
Instance.new("UICorner", gripResize).CornerRadius = UDim.new(0, 4)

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
        -- Permite agrandar y achicar libremente (solo topes mínimos duros)
        local nuevoAlto = math.max(MIN_ALTO_FRAME, inicioTamano.Y + delta.Y)
        framePrincipal.Size = UDim2.new(0, nuevoAncho, 0, nuevoAlto)
        framePrincipal:SetAttribute("AnchoOriginal", nuevoAncho)
        framePrincipal:SetAttribute("AltoOriginal", nuevoAlto - ALTO_SUPERIOR)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if (input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch) and redimensionando then
        redimensionando = false
        framePrincipal.Draggable = true
    end
end)

btnMin.MouseButton1Click:Connect(function()
    minimizado = not minimizado
    local ancho = framePrincipal:GetAttribute("AnchoOriginal") or ANCHO_BASE
    local alto = framePrincipal:GetAttribute("AltoOriginal") or ALTO_BASE
    if minimizado then
        content.Visible = false
        gripResize.Visible = false
        letraA.Visible = false
        framePrincipal.Size = UDim2.new(0, ancho, 0, ALTO_SUPERIOR)
        btnMin.Text = "+"
    else
        content.Visible = true
        gripResize.Visible = true
        letraA.Visible = true
        framePrincipal.Size = UDim2.new(0, ancho, 0, alto + ALTO_SUPERIOR)
        btnMin.Text = "-"
        task.defer(ajustarAltura) -- recalcula el alto exacto al reabrir
    end
end)

task.wait(0.3)
actualizarListaJugadores()
task.defer(ajustarAltura)

print("✅ AA.toki v37 cargado | idioma:", lang, "(", tostring(LocalPlayer.LocaleId), ")")

-- ==================================================
-- 🔐 SERVIDOR OPCIONAL (expulsa de verdad a otros jugadores)
-- Pega esto en un Script NORMAL dentro de ServerScriptService.
-- Un LocalScript no puede expulsar a otros; esto sí:
-- ==================================================
--[[
local Players = game:GetService("Players")
local PERMITIDOS = {
    [9464001277] = true,
    [8717732423] = true,
    [8861143311] = true,
    [4897228527] = true,
}
Players.PlayerAdded:Connect(function(plr)
    if not PERMITIDOS[plr.UserId] then
        plr:Kick("🔒 No autorizado para usar esta herramienta.")
    end
end)
-- ]]