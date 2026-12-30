-- ScriptBlox GUI - Laboratório de Ovo
-- Executor: ScriptBlox
-- Versão: 4.1

local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/Kavo.lua"))()
local Window = Library.CreateLib("Ovo Lab Hack", "Synapse")

-- Serviços
local Players = game:GetService("Players")
local TeleportService = game:GetService("TeleportService")
local LocalPlayer = Players.LocalPlayer

-- Abas
local MainTab = Window:NewTab("Principal")
local FarmTab = Window:NewTab("Farm")
local PlayerTab = Window:NewTab("Jogador")
local VisualTab = Window:NewTab("Visual")
local TeleportTab = Window:NewTab("Teleporte")
local OvosTab = Window:NewTab("Ovos")
local MiscTab = Window:NewTab("Misc")

-- Variáveis globais
getgenv().AutoFarm = false
getgenv().AutoCollect = false
getgenv().Noclip = false
getgenv().ESP = false
getgenv().OvoESP = false
getgenv().AutoOvo = false
getgenv().AutoChocar = false
getgenv().Invisible = false
getgenv().Rainbow = false
getgenv().FarmSpeed = getgenv().FarmSpeed or 10
getgenv().WalkSpeed = getgenv().WalkSpeed or 16
getgenv().JumpPower = getgenv().JumpPower or 50

-- ============================================================
-- Utilidades
-- ============================================================

local ActiveLoops = {}
local LoopTokens = {}

local function StartLoop(name, interval, callback)
    if ActiveLoops[name] then
        return
    end
    local token = {}
    LoopTokens[name] = token
    ActiveLoops[name] = true
    task.spawn(function()
        while LoopTokens[name] == token do
            local ok, err = pcall(callback)
            if not ok then
                warn("[Ovo Lab Hack] Erro no loop '" .. name .. "': " .. tostring(err))
            end
            local waitTime = interval
            if type(interval) == "function" then
                waitTime = interval()
            end
            task.wait(waitTime)
        end
    end)
end

local function StopLoop(name)
    ActiveLoops[name] = false
    LoopTokens[name] = nil
end

local function StopAllLoops()
    getgenv().AutoFarm = false
    getgenv().AutoCollect = false
    getgenv().Noclip = false
    getgenv().ESP = false
    getgenv().OvoESP = false
    getgenv().AutoOvo = false
    getgenv().AutoChocar = false
    getgenv().Rainbow = false
    for name in pairs(ActiveLoops) do
        ActiveLoops[name] = false
        LoopTokens[name] = nil
    end
end

local function GetCharacter()
    local char = LocalPlayer.Character
    if not char then
        return nil, nil, nil
    end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then
        return nil, nil, nil
    end
    return char, hrp, hum
end

local function NameHas(name, keys)
    local lower = string.lower(name)
    for _, key in ipairs(keys) do
        if string.find(lower, key, 1, true) then
            return true
        end
    end
    return false
end

-- Retorna o CFrame de um alvo (BasePart ou Model) sem erros de API
local function GetTargetCFrame(inst)
    if inst == nil then
        return nil
    end
    local ok, cf = pcall(function()
        if inst:IsA("BasePart") then
            return inst.CFrame
        elseif inst:IsA("Model") then
            return inst:GetPivot()
        end
        return nil
    end)
    if ok then
        return cf
    end
    return nil
end

local function GetAdorneePart(inst)
    if inst == nil then
        return nil
    end
    if inst:IsA("BasePart") then
        return inst
    end
    if inst:IsA("Model") then
        return inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart")
    end
    return nil
end

local function TeleportTo(targetCFrame, offsetY)
    if targetCFrame == nil then
        return false
    end
    local char = LocalPlayer.Character
    if not char then
        return false
    end
    local ok = pcall(function()
        char:PivotTo(targetCFrame + Vector3.new(0, offsetY or 3, 0))
    end)
    return ok
end

local function NearestTargetCFrame(list, originPos)
    local closestCFrame = nil
    local closestDist = math.huge
    for _, item in ipairs(list) do
        local cf = GetTargetCFrame(item)
        if cf then
            local dist = (cf.Position - originPos).Magnitude
            if dist < closestDist then
                closestDist = dist
                closestCFrame = cf
            end
        end
    end
    return closestCFrame
end

local function InteractWith(inst)
    if inst == nil then
        return
    end
    for _, v in ipairs(inst:GetDescendants()) do
        if v:IsA("ClickDetector") then
            pcall(function()
                fireclickdetector(v)
            end)
        elseif v:IsA("ProximityPrompt") then
            pcall(function()
                fireproximityprompt(v)
            end)
        end
    end
end

-- ============================================================
-- Buscas no mapa
-- ============================================================

-- Função para encontrar ovos
local function FindOvos()
    local ovos = {}
    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("BasePart") or v:IsA("Model") then
            if NameHas(v.Name, {"ovo", "egg"}) then
                -- Evita duplicar partes que já pertencem a um modelo de ovo
                local parentIsOvo = false
                if v:IsA("BasePart") and v.Parent and v.Parent:IsA("Model") then
                    parentIsOvo = NameHas(v.Parent.Name, {"ovo", "egg"})
                end
                if not parentIsOvo then
                    table.insert(ovos, v)
                end
            end
        end
    end
    return ovos
end

-- Função para encontrar itens coletáveis
local function FindCollectibles()
    local items = {}
    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            local interactable = v:FindFirstChild("TouchInterest") ~= nil
                or v:FindFirstChildOfClass("ProximityPrompt") ~= nil
                or v:FindFirstChildOfClass("ClickDetector") ~= nil
            if interactable and NameHas(v.Name, {"coin", "moeda", "item", "ovo", "egg", "money"}) then
                table.insert(items, v)
            end
        end
    end
    return items
end

-- Função para encontrar incubadoras
local function FindIncubadoras()
    local incubadoras = {}
    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("Model") and NameHas(v.Name, {"incub", "choca", "maquina"}) then
            table.insert(incubadoras, v)
        end
    end
    return incubadoras
end

-- ============================================================
-- Seção Principal
-- ============================================================
local MainSection = MainTab:NewSection("Controles Principais")

MainSection:NewButton("Carregar Auto Farm Completo", "Ativa farm automático de recursos", function()
    getgenv().AutoFarm = true
    StartLoop("AutoFarm", 0.1, function()
        if not getgenv().AutoFarm then
            StopLoop("AutoFarm")
            return
        end
        local char, hrp = GetCharacter()
        if not char then
            return
        end
        local items = FindCollectibles()
        if #items > 0 then
            -- Teleporta para o item mais próximo
            local cf = NearestTargetCFrame(items, hrp.Position)
            if cf then
                TeleportTo(cf, 3)
            end
        end
    end)
end)

MainSection:NewButton("Parar Auto Farm", "Desativa o farm automático", function()
    getgenv().AutoFarm = false
    getgenv().AutoCollect = false
    getgenv().AutoOvo = false
    StopLoop("AutoFarm")
    StopLoop("FarmOvos")
    StopLoop("FarmMoedas")
    StopLoop("AutoCollect")
    StopLoop("AutoOvo")
end)

MainSection:NewToggle("Auto Coletar Ovos", "Coleta ovos automaticamente", function(state)
    getgenv().AutoCollect = state
    if state then
        StartLoop("AutoCollect", 0.5, function()
            if not getgenv().AutoCollect then
                StopLoop("AutoCollect")
                return
            end
            local char, hrp = GetCharacter()
            if not char then
                return
            end
            local ovos = FindOvos()
            for _, ovo in ipairs(ovos) do
                if not getgenv().AutoCollect then
                    break
                end
                local cf = GetTargetCFrame(ovo)
                if cf then
                    TeleportTo(cf, 3)
                    task.wait(0.1)
                end
            end
        end)
    else
        StopLoop("AutoCollect")
    end
end)

-- ============================================================
-- Seção Farm
-- ============================================================
local FarmSection = FarmTab:NewSection("Opções de Farm")

local function FarmInterval()
    return math.clamp(1 / math.max(getgenv().FarmSpeed or 10, 1), 0.05, 1)
end

FarmSection:NewButton("Farm de Ovos Infinito", "Farm contínuo de ovos", function()
    getgenv().AutoFarm = true
    StartLoop("FarmOvos", FarmInterval, function()
        if not getgenv().AutoFarm then
            StopLoop("FarmOvos")
            return
        end
        local char, hrp = GetCharacter()
        if not char then
            return
        end
        local ovos = FindOvos()
        if #ovos > 0 then
            local cf = NearestTargetCFrame(ovos, hrp.Position)
            if cf then
                TeleportTo(cf, 3)
            end
        end
    end)
end)

FarmSection:NewButton("Farm de Moedas", "Farm automático de moedas", function()
    getgenv().AutoFarm = true
    StartLoop("FarmMoedas", FarmInterval, function()
        if not getgenv().AutoFarm then
            StopLoop("FarmMoedas")
            return
        end
        local char, hrp = GetCharacter()
        if not char then
            return
        end
        for _, v in ipairs(workspace:GetDescendants()) do
            if not getgenv().AutoFarm then
                break
            end
            if v:IsA("BasePart") and NameHas(v.Name, {"coin", "moeda", "money"}) then
                if v:FindFirstChild("TouchInterest") or v:FindFirstChildOfClass("ProximityPrompt") then
                    TeleportTo(v.CFrame, 3)
                    task.wait(0.1)
                end
            end
        end
    end)
end)

FarmSection:NewSlider("Velocidade do Farm", "Ajusta velocidade do farm", 100, 10, function(v)
    getgenv().FarmSpeed = v
end)

-- ============================================================
-- Seção Jogador
-- ============================================================
local PlayerSection = PlayerTab:NewSection("Controles do Jogador")

PlayerSection:NewSlider("Velocidade", "Ajusta velocidade do jogador", 500, 16, function(v)
    getgenv().WalkSpeed = v
    local char, hrp, hum = GetCharacter()
    if hum then
        hum.WalkSpeed = v
    end
end)

PlayerSection:NewSlider("Pulo", "Ajusta altura do pulo", 500, 50, function(v)
    getgenv().JumpPower = v
    local char, hrp, hum = GetCharacter()
    if hum then
        pcall(function()
            hum.UseJumpPower = true
        end)
        hum.JumpPower = v
    end
end)

local NoclipOriginals = {}

PlayerSection:NewToggle("Noclip", "Atravessa paredes", function(state)
    getgenv().Noclip = state
    if state then
        StartLoop("Noclip", 0.1, function()
            if not getgenv().Noclip then
                StopLoop("Noclip")
                return
            end
            local char = LocalPlayer.Character
            if not char then
                return
            end
            for _, v in ipairs(char:GetDescendants()) do
                if v:IsA("BasePart") then
                    if NoclipOriginals[v] == nil then
                        NoclipOriginals[v] = v.CanCollide
                    end
                    v.CanCollide = false
                end
            end
        end)
    else
        StopLoop("Noclip")
        for part, value in pairs(NoclipOriginals) do
            if part and part.Parent then
                pcall(function()
                    part.CanCollide = value
                end)
            end
        end
        NoclipOriginals = {}
    end
end)

PlayerSection:NewToggle("Invisível", "Fica invisível", function(state)
    getgenv().Invisible = state
    local char = LocalPlayer.Character
    if char then
        for _, v in ipairs(char:GetDescendants()) do
            if v:IsA("BasePart") then
                v.Transparency = state and 1 or 0
            end
        end
    end
end)

-- Reaplica velocidade, pulo, invisibilidade e noclip ao renascer
LocalPlayer.CharacterAdded:Connect(function(char)
    task.wait(1)
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        hum.WalkSpeed = getgenv().WalkSpeed or 16
        pcall(function()
            hum.UseJumpPower = true
        end)
        hum.JumpPower = getgenv().JumpPower or 50
    end
    for _, v in ipairs(char:GetDescendants()) do
        if v:IsA("BasePart") then
            if getgenv().Invisible then
                v.Transparency = 1
            end
            if getgenv().Noclip then
                v.CanCollide = false
            end
        end
    end
end)

-- ============================================================
-- Seção Visual
-- ============================================================
local VisualSection = VisualTab:NewSection("Opções Visuais")

local ESPGuis = {}
local OvoESPGuis = {}
local RainbowOriginals = {}

local function CreatePlayerESP(player, head)
    local billboard = Instance.new("BillboardGui")
    billboard.Name = "ESP"
    billboard.Size = UDim2.new(0, 100, 0, 30)
    billboard.StudsOffset = Vector3.new(0, 2, 0)
    billboard.Adornee = head
    billboard.AlwaysOnTop = true
    billboard.ResetOnSpawn = false

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = player.Name
    label.TextColor3 = Color3.fromRGB(255, 0, 0)
    label.TextStrokeTransparency = 0
    label.TextSize = 14
    label.Parent = billboard

    billboard.Parent = head
    return billboard
end

local function CreateOvoESP(part)
    local billboard = Instance.new("BillboardGui")
    billboard.Name = "OvoESP"
    billboard.Size = UDim2.new(0, 50, 0, 20)
    billboard.Adornee = part
    billboard.AlwaysOnTop = true
    billboard.ResetOnSpawn = false

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = "🥚"
    label.TextColor3 = Color3.fromRGB(255, 255, 255)
    label.TextStrokeTransparency = 0
    label.TextSize = 14
    label.Parent = billboard

    billboard.Parent = part
    return billboard
end

VisualSection:NewToggle("ESP Jogadores", "Mostra jogadores", function(state)
    getgenv().ESP = state
    if state then
        StartLoop("ESP", 0.25, function()
            if not getgenv().ESP then
                StopLoop("ESP")
                return
            end
            -- Limpa marcações antigas (jogador saiu ou renasceu)
            for plr, gui in pairs(ESPGuis) do
                if (not plr.Parent) or (not gui) or (not gui.Parent) then
                    if gui then
                        gui:Destroy()
                    end
                    ESPGuis[plr] = nil
                end
            end
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= LocalPlayer then
                    local char = plr.Character
                    if char then
                        local head = char:FindFirstChild("Head")
                        if head and not ESPGuis[plr] then
                            local gui = CreatePlayerESP(plr, head)
                            ESPGuis[plr] = gui
                        end
                    end
                end
            end
        end)
    else
        StopLoop("ESP")
        for plr, gui in pairs(ESPGuis) do
            if gui then
                gui:Destroy()
            end
            ESPGuis[plr] = nil
        end
        ESPGuis = {}
    end
end)

VisualSection:NewToggle("ESP Ovos", "Mostra ovos no mapa", function(state)
    getgenv().OvoESP = state
    if state then
        StartLoop("OvoESP", 0.5, function()
            if not getgenv().OvoESP then
                StopLoop("OvoESP")
                return
            end
            for ovo, gui in pairs(OvoESPGuis) do
                if (not gui) or (not gui.Parent) or (not ovo.Parent) then
                    if gui then
                        gui:Destroy()
                    end
                    OvoESPGuis[ovo] = nil
                end
            end
            for _, ovo in ipairs(FindOvos()) do
                if not OvoESPGuis[ovo] then
                    local part = GetAdorneePart(ovo)
                    if part then
                        local gui = CreateOvoESP(part)
                        OvoESPGuis[ovo] = gui
                    end
                end
            end
        end)
    else
        StopLoop("OvoESP")
        for ovo, gui in pairs(OvoESPGuis) do
            if gui then
                gui:Destroy()
            end
            OvoESPGuis[ovo] = nil
        end
        OvoESPGuis = {}
    end
end)

VisualSection:NewToggle("Rainbow", "Muda cores do personagem", function(state)
    getgenv().Rainbow = state
    if state then
        StartLoop("Rainbow", 0.1, function()
            if not getgenv().Rainbow then
                StopLoop("Rainbow")
                return
            end
            local char = LocalPlayer.Character
            if not char then
                return
            end
            for _, v in ipairs(char:GetDescendants()) do
                if v:IsA("BasePart") then
                    if RainbowOriginals[v] == nil then
                        RainbowOriginals[v] = v.Color
                    end
                    v.BrickColor = BrickColor.random()
                end
            end
        end)
    else
        StopLoop("Rainbow")
        for part, color in pairs(RainbowOriginals) do
            if part and part.Parent then
                pcall(function()
                    part.Color = color
                end)
            end
        end
        RainbowOriginals = {}
    end
end)

-- ============================================================
-- Seção Teleporte
-- ============================================================
local TeleportSection = TeleportTab:NewSection("Teleporte Rápido")

TeleportSection:NewButton("Teleporte para Spawn", "Vai para o spawn", function()
    local char, hrp = GetCharacter()
    if not char then
        return
    end
    local spawnLocation = workspace:FindFirstChildWhichIsA("SpawnLocation", true)
    local cf = CFrame.new(0, 50, 0)
    if spawnLocation then
        cf = spawnLocation.CFrame + Vector3.new(0, 5, 0)
    end
    TeleportTo(cf, 0)
end)

TeleportSection:NewButton("Teleporte para Ovos", "Vai para o ovo mais próximo", function()
    local char, hrp = GetCharacter()
    if not char then
        return
    end
    local ovos = FindOvos()
    if #ovos > 0 then
        local cf = NearestTargetCFrame(ovos, hrp.Position)
        if cf then
            TeleportTo(cf, 3)
        end
    end
end)

TeleportSection:NewButton("Teleporte para Incubadora", "Vai para a incubadora mais próxima", function()
    local char, hrp = GetCharacter()
    if not char then
        return
    end
    local incubadoras = FindIncubadoras()
    if #incubadoras > 0 then
        local cf = NearestTargetCFrame(incubadoras, hrp.Position)
        if cf then
            TeleportTo(cf, 3)
        end
    end
end)

-- ============================================================
-- Seção Ovos
-- ============================================================
local OvosSection = OvosTab:NewSection("Controles de Ovos")

OvosSection:NewToggle("Auto Ovo", "Automaticamente vai até ovos", function(state)
    getgenv().AutoOvo = state
    if state then
        StartLoop("AutoOvo", 0.1, function()
            if not getgenv().AutoOvo then
                StopLoop("AutoOvo")
                return
            end
            local char, hrp = GetCharacter()
            if not char then
                return
            end
            local ovos = FindOvos()
            if #ovos > 0 then
                local cf = NearestTargetCFrame(ovos, hrp.Position)
                if cf then
                    TeleportTo(cf, 3)
                end
            end
        end)
    else
        StopLoop("AutoOvo")
    end
end)

OvosSection:NewToggle("Auto Chocar Ovos", "Choca ovos automaticamente", function(state)
    getgenv().AutoChocar = state
    if state then
        StartLoop("AutoChocar", 1.5, function()
            if not getgenv().AutoChocar then
                StopLoop("AutoChocar")
                return
            end
            local char, hrp = GetCharacter()
            if not char then
                return
            end
            local incubadoras = FindIncubadoras()
            if #incubadoras > 0 then
                local cf = NearestTargetCFrame(incubadoras, hrp.Position)
                if cf then
                    TeleportTo(cf, 3)
                    task.wait(0.5)
                    -- Simula interação com a incubadora mais próxima
                    local alvo = incubadoras[1]
                    for _, inc in ipairs(incubadoras) do
                        local icf = GetTargetCFrame(inc)
                        if icf and (icf.Position - cf.Position).Magnitude < 0.01 then
                            alvo = inc
                            break
                        end
                    end
                    InteractWith(alvo)
                end
            end
        end)
    else
        StopLoop("AutoChocar")
    end
end)

-- ============================================================
-- Seção Misc
-- ============================================================
local MiscSection = MiscTab:NewSection("Extras")

MiscSection:NewButton("Rejoin Server", "Reconecta ao servidor", function()
    local ok = pcall(function()
        TeleportService:Teleport(game.PlaceId, LocalPlayer)
    end)
    if not ok then
        pcall(function()
            TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
        end)
    end
end)

MiscSection:NewButton("Destruir GUI", "Remove a interface", function()
    StopAllLoops()
    for plr, gui in pairs(ESPGuis) do
        if gui then
            gui:Destroy()
        end
    end
    for ovo, gui in pairs(OvoESPGuis) do
        if gui then
            gui:Destroy()
        end
    end
    ESPGuis = {}
    OvoESPGuis = {}
    if Library and type(Library.Destroy) == "function" then
        pcall(function()
            Library:Destroy()
        end)
    end
end)

MiscSection:NewKeybind("Toggle GUI", "Mostra/oculta a GUI", Enum.KeyCode.RightShift, function()
    if Library and type(Library.Toggle) == "function" then
        pcall(function()
            Library:Toggle()
        end)
    elseif Library and Library.ScreenGui then
        Library.ScreenGui.Enabled = not Library.ScreenGui.Enabled
    end
end)

print("Ovo Lab Hack v4.1 carregado com sucesso!")
