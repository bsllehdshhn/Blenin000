-- ==================================================
-- 🎩 CARTOLA HUB | BLENIN OFFICIAL 🎩
-- ⚡ VERSÃO FINAL COMPLETA | ABA 9 ATUALIZADA
-- ==================================================

pcall(function() getgenv().CARTOLA = nil end)
pcall(function() getgenv().CARTOLA_IA = nil end)
pcall(function() if getgenv().CARTOLA_GUI then getgenv().CARTOLA_GUI:Destroy() end end)
pcall(function() if getgenv().CARTOLA_NOTIF then getgenv().CARTOLA_NOTIF:Destroy() end end)
pcall(function() if game:GetService("CoreGui"):FindFirstChild("INTRO_CARTOLA") then game:GetService("CoreGui").INTRO_CARTOLA:Destroy() end end)

local Run = game:GetService("RunService")
local Plrs = game:GetService("Players")
local WS = workspace
local SOM = game:GetService("SoundService")
local Lighting = game:GetService("Lighting")
local plr = Plrs.LocalPlayer
local char, hrp, hum = nil, nil, nil

local C = {
    fundo       = Color3.fromHex("#151823"),
    fundo2      = Color3.fromHex("#1e2233"),
    fundo3      = Color3.fromHex("#2a2f45"),
    destaque    = Color3.fromHex("#4f46e5"),
    ligado      = Color3.fromHex("#22c55e"),
    aviso       = Color3.fromHex("#f59e0b"),
    erro        = Color3.fromHex("#ef4444"),
    texto       = Color3.fromHex("#f1f5f9"),
    texto2      = Color3.fromHex("#94a3b8")
}
local TAM_BOTAO = UDim2.new(.95,0,.041,0)
local BOTAO_MENU, JANELA, TOPO = nil, nil, nil
local RAINBOW_ATIVO = false

local function NOVO(t,p)
    local o=Instance.new(t)
    for k,v in pairs(p or {})do pcall(function() o[k]=v end) end
    return o
end

-- ==================================================
-- 🖥️ INTRO
-- ==================================================
local IntroGui = NOVO("ScreenGui", {Name = "INTRO_CARTOLA", ResetOnSpawn = false, Parent = game:GetService("CoreGui")})
local FundoPreto = NOVO("Frame", {Parent = IntroGui, Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = Color3.fromRGB(0, 0, 0), ZIndexBehavior = Enum.ZIndexBehavior.Sibling})

local IntroSound = NOVO("Sound", {Parent = FundoPreto, SoundId = "rbxassetid://77654661905802", Volume = 0.7, Looped = true})
IntroSound:Play()

local InfoTexto = NOVO("TextLabel", {Parent = FundoPreto, Size = UDim2.new(0.9, 0, 0.2, 0), Position = UDim2.new(0.05, 0, 0.05, 0), BackgroundTransparency = 1, Text = "CONTEÚDO DO SCRIPT:\n• Movimentação Avançada • Modo Deus & NoClip • Invisibilidade Total • Multi-Escala de Tamanho • Laser + Luz na Cartola 🎩 • Teleporte • Músicas • Cores Animadas • Ferramentas Ocultas", TextColor3 = C.texto2, TextSize = 18, TextWrapped = true, Font = Enum.Font.SourceSansItalic})
local TituloIntro = NOVO("TextLabel", {Parent = FundoPreto, Size = UDim2.new(0.8, 0, 0.1, 0), Position = UDim2.new(0.1, 0, 0.45, 0), BackgroundTransparency = 1, Text = "CARTOLA HUB 🎩", TextColor3 = Color3.fromRGB(255, 255, 255), TextSize = 45, Font = Enum.Font.GothamBold})
local ContadorTexto = NOVO("TextLabel", {Parent = FundoPreto, Size = UDim2.new(0.8, 0, 0.1, 0), Position = UDim2.new(0.1, 0, 0.58, 0), BackgroundTransparency = 1, Text = "Carregando em 10 segundos...", TextColor3 = C.destaque, TextSize = 25, Font = Enum.Font.Gotham})

for i = 10, 1, -1 do
    ContadorTexto.Text = "Iniciando em " .. i .. " segundos..."
    task.wait(1)
end

InfoTexto:Destroy()
TituloIntro:Destroy()
ContadorTexto:Destroy()

local HackerTexto = NOVO("TextLabel", {Parent = FundoPreto, Size = UDim2.new(0.8, 0, 0.1, 0), Position = UDim2.new(0.1, 0, 0.45, 0), BackgroundTransparency = 1, Text = "👾 Vendo sistema...", TextColor3 = Color3.fromRGB(0, 255, 0), TextSize = 35, Font = Enum.Font.Code, ZIndex = 5})
local LetreirosFrame = NOVO("Frame", {Parent = FundoPreto, Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1})

local caracteres = {"0", "1", "X", "Y", "9", "A", "F", "7", "§", "Δ", "Ø", "æ", "6", "3", "N", "K"}
local ativoHacker = true

task.spawn(function()
    while ativoHacker do
        task.wait(0.05)
        local xPos = math.random()
        local textoCodigo = ""
        for i = 1, math.random(10, 25) do
            textoCodigo = textoCodigo .. caracteres[math.random(1, #caracteres)] .. "\n"
        end
        local Coluna = NOVO("TextLabel", {Parent = LetreirosFrame, Size = UDim2.new(0.05, 0, 0.8, 0), Position = UDim2.new(xPos, 0, -0.5, 0), BackgroundTransparency = 1, Text = textoCodigo, TextColor3 = Color3.fromRGB(0, math.random(150, 255), 0), TextSize = math.random(12, 18), Font = Enum.Font.Code, TextYAlignment = Enum.TextYAlignment.Top})
        Coluna:TweenPosition(UDim2.new(xPos, 0, 1.2, 0), Enum.EasingDirection.Out, Enum.EasingStyle.Linear, math.random(1, 3), true, function() Coluna:Destroy() end)
    end
end)

for i = 5, 1, -1 do
    HackerTexto.Text = "👾 Vendo sistema... (" .. i .. "s)"
    task.wait(1)
end

ativoHacker = false
IntroSound:Stop() 
IntroGui:Destroy()

-- ==================================================
-- 🔧 SISTEMA PRINCIPAL
-- ==================================================
local NOTIF_GUI = NOVO("ScreenGui",{Name="CARTOLA_NOTIF", ResetOnSpawn=false, Parent=plr:WaitForChild("PlayerGui",10)})
getgenv().CARTOLA_NOTIF = NOTIF_GUI

local function NOTIFICAR(msg,cor)
    local N = NOVO("Frame",{Parent=NOTIF_GUI, Size=UDim2.new(0,290,0,48), Position=UDim2.new(1,-300,1,-60), BackgroundColor3=C.fundo2})
    NOVO("UICorner",{Parent=N, CornerRadius=UDim.new(12)})
    NOVO("UIStroke",{Parent=N, Color=cor or C.destaque, Thickness=2})
    NOVO("TextLabel",{Parent=N, Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Text=msg, TextColor3=C.texto, TextScaled=true})
    task.spawn(function() task.wait(3) N:Destroy() end)
end

local SOM_ATUAL = NOVO("Sound",{Parent=SOM, Volume=0.7, Looped=false})
local MUSICAS = {
    {"🎵 É o Antares - Tática Play", 122938948937941},
    {"🎵 Montagem Intergalactica", 120182857206973},
    {"🎵 Vou Te Comer e Te Bloquear", 82961929482734},
    {"🎵 Every Single Day", 101766563257839},
    {"🎵 Automotivo Místico", 97819397961609},
    {"🎵 Vai Rebola Pro Pai", 113169253847228},
    {"🎵 Malandra", 83544432960430},
    {"🎵 Violen Funk", 104767744632555},
    {"🎵 Nat Funk", 107416893652681},
    {"🎵 Vem Socando Vs Soca", 97427751484041},
    {"🎵 Amor Falso - MC Rogerinho", 120434720311627},
    {"🎵 7.9PLX (Remake)", 77654661905802}
}

local function TOCAR_MUSICA(id)
    SOM_ATUAL:Stop() task.wait(0.1)
    SOM_ATUAL.SoundId = "rbxassetid://"..tostring(id)
    SOM_ATUAL:Play()
end

local S = {VEL=16, DEUS=false, NC=false, INVIS=false, PEGAR_ITENS=false, NAO_VOLTAR=true, P1=nil, BASE=nil, CEU_TERROR=false, CHAO_SANGUE=false, FOGO_MAPA=false, LASER_CABECA=false}
local function ATT()
    char = plr.Character or plr.CharacterAdded:Wait()
    hrp = char:WaitForChild("HumanoidRootPart",8)
    hum = char:WaitForChild("Humanoid",8)
    if hum then hum.WalkSpeed = S.VEL end
end
pcall(ATT) plr.CharacterAdded:Connect(ATT)

local OrgLighting = {TimeOfDay = Lighting.TimeOfDay, Ambient = Lighting.Ambient, OutdoorAmbient = Lighting.OutdoorAmbient, FogColor = Lighting.FogColor, FogEnd = Lighting.FogEnd}
local LaserPart, LuzFrente = nil, nil

Run.Heartbeat:Connect(function()
    if not hum or not hrp or not char then return end
    if hum.WalkSpeed ~= S.VEL then hum.WalkSpeed = S.VEL end
    if S.DEUS then hum.MaxHealth=math.huge hum.Health=math.huge end
    if S.NC then for _,v in pairs(char:GetDescendants())do if v:IsA("BasePart")then v.CanCollide=false end end end
    if S.INVIS then for _,v in pairs(char:GetDescendants())do if v:IsA("BasePart")then v.Transparency=1 end end
    else for _,v in pairs(char:GetDescendants())do if v:IsA("BasePart") and v.Name ~= "LaserCartolaPart" then v.Transparency=0 end end end
    if S.LASER_CABECA then
        local cabeca = char:FindFirstChild("Head")
        if cabeca then
            if not LaserPart then LaserPart = NOVO("Part", {Name = "LaserCartolaPart", Workspace = WS, Anchored = true, CanCollide = false, Material = Enum.Material.Neon, Color = Color3.fromRGB(255, 0, 0), Transparency = 0.2}) end
            if not LuzFrente then LuzFrente = NOVO("SpotLight", {Parent = cabeca, Color = Color3.fromRGB(255, 255, 200), Brightness = 4, Range = 60, Angle = 50, Face = Enum.NormalId.Front}) end
            local origem = (cabeca.CFrame * CFrame.new(0, 1.5, -0.6)).Position
            local direcao = cabeca.CFrame.LookVector
            local resultadoRay = WS:Raycast(origem, direcao * 200)
            local posFinal = resultadoRay and resultadoRay.Position or origem + (direcao * 200)
            local dist = (origem - posFinal).Magnitude
            LaserPart.Size = Vector3.new(0.15, 0.15, dist)
            LaserPart.CFrame = CFrame.lookAt(origem, posFinal) * CFrame.new(0, 0, -dist/2)
        end
    else
        if LaserPart then LaserPart:Destroy() LaserPart = nil end
        if LuzFrente then LuzFrente:Destroy() LuzFrente = nil end
    end
    if S.CHAO_SANGUE then for _,v in pairs(WS:GetDescendants())do if v:IsA("BasePart") and not v:IsDescendantOf(char) and (v.Size.Y<=2 or v.Name:lower():find("floor") or v.Name:lower():find("base")) then v.Color=Color3.fromRGB(150,0,0) end end end
    if S.FOGO_MAPA and math.random(1,40)==1 and hrp then
        local p = NOVO("Part", {Workspace=WS, Size=Vector3.new(2,0.2,2), Position=hrp.Position+Vector3.new(math.random(-25,25),-3,math.random(-25,25)), Anchored=true, CanCollide=false, Transparency=1})
        NOVO("Fire", {Parent=p, Heat=15, Size=10})
        task.spawn(function() task.wait(5) p:Destroy() end)
    end
    if RAINBOW_ATIVO and TOPO and BOTAO_MENU then
        local corRainbow = Color3.fromHSV((tick()%5)/5, 1, 1)
        TOPO.BackgroundColor3 = corRainbow
        BOTAO_MENU.BackgroundColor3 = corRainbow
    end
end)

local GUI = NOVO("ScreenGui",{Name="CARTOLA_GUI", ResetOnSpawn=false, Parent=plr:WaitForChild("PlayerGui",10)})
getgenv().CARTOLA_GUI = GUI

BOTAO_MENU = NOVO("TextButton",{Parent=GUI, Size=UDim2.new(0,42,0,42), Position=UDim2.new(.92,-21,.05,0), BackgroundColor3=C.destaque, Text="🎩", TextColor3=C.texto, TextScaled=true})
NOVO("UICorner",{Parent=BOTAO_MENU, CornerRadius=UDim.new(12)})
JANELA = NOVO("Frame",{Parent=GUI, Size=UDim2.new(.91,0,.74,0), Position=UDim2.new(.045,0,.13,0), BackgroundColor3=C.fundo, Visible=false})

TOPO = NOVO("Frame",{Parent=JANELA, Size=UDim2.new(1,0,.07,0), BackgroundColor3=C.destaque})
NOVO("TextLabel",{Parent=TOPO, Size=UDim2.new(.65,0,1,0), Position=UDim2.new(.04,0,0,0), BackgroundTransparency=1, Text="🎩 CARTOLA HUB 🎩", TextColor3=C.texto, TextScaled=true})
local FECHAR = NOVO("TextButton",{Parent=TOPO, Size=UDim2.new(.07,0,.7,0), Position=UDim2.new(.91,0,.15,0), BackgroundColor3=C.erro, Text="✕", TextColor3=C.texto, TextScaled=true})
FECHAR.MouseButton1Click:Connect(function() GUI:Destroy() NOTIF_GUI:Destroy() if LaserPart then LaserPart:Destroy() end if LuzFrente then LuzFrente:Destroy() end end)

local ABERTO=false BOTAO_MENU.MouseButton1Click:Connect(function() ABERTO=not ABERTO JANELA.Visible=ABERTO end)

local LADO = NOVO("Frame",{Parent=JANELA, Size=UDim2.new(.27,0,.93,0), Position=UDim2.new(0,0,.07,0), BackgroundColor3=C.fundo2})
local LST = NOVO("Frame",{Parent=LADO, Size=UDim2.new(.92,0,.96,0), Position=UDim2.new(.04,0,.02,0)})
NOVO("UIListLayout",{Parent=LST, Padding=UDim.new(0,5)})
local CONTEUDO = NOVO("Frame",{Parent=JANELA, Size=UDim2.new(.71,0,.93,0), Position=UDim2.new(.28,0,.07,0), BackgroundTransparency=1})
local PAG, ABAS, ABA_ATUAL = {}, {}, 1

local function ABA(icone,nome,id)
    local BT = NOVO("TextButton",{Parent=LST, Size=UDim2.new(.95,0,.06,0), BackgroundColor3=id==ABA_ATUAL and C.destaque or C.fundo3, Text=icone.." "..nome, TextColor3=C.texto, TextXAlignment=Enum.TextXAlignment.Left, TextScaled=true})
    NOVO("UICorner",{Parent=BT, CornerRadius=UDim.new(8)})
    PAG[id] = NOVO("ScrollingFrame",{Parent=CONTEUDO, Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ScrollBarThickness=3, Visible=id==ABA_ATUAL})
    NOVO("UIListLayout",{Parent=PAG[id], Padding=UDim.new(0,5)})
    BT.MouseButton1Click:Connect(function() ABA_ATUAL=id for i=1,#ABAS do ABAS[i].BackgroundColor3=C.fundo3 PAG[i].Visible=false end BT.BackgroundColor3=C.destaque PAG[id].Visible=true end)
    ABAS[id]=BT
end

ABA("🏠","Movimento",1)
ABA("👤","Jogador",2)
ABA("🛡️","Segurança",3)
ABA("📍","Teleporte",4)
ABA("📦","Itens",5)
ABA("🎵","Músicas",6)
ABA("🎨","Cores",7)
ABA("👻","Terror",8)
ABA("🎭","Scripts",9)
ABA("🎮","Recomendados",10)
ABA("ℹ","Informações",11)
ABA("💬","Conversar IA",12)
ABA("🧠","Criar com IA",13)

local function FUN_TOGGLE(pai,txt,var,fn_custom)
    local BT = NOVO("TextButton",{Parent=pai, Size=TAM_BOTAO, BackgroundColor3=C.fundo3, Text=txt.." [DESLIGADO]", TextColor3=C.texto, TextScaled=true})
    NOVO("UICorner",{Parent=BT, CornerRadius=UDim.new(8)})
    BT.MouseButton1Click:Connect(function()
        S[var]=not S[var] 
        BT.BackgroundColor3=S[var] and C.ligado or C.fundo3 
        BT.Text=txt.." ["..(S[var] and "LIGADO" or "DESLIGADO").."]"
        if fn_custom then fn_custom(S[var]) end
    end)
end
local function FUN_ACAO(pai,txt,fn)
    local BT = NOVO("TextButton",{Parent=pai, Size=TAM_BOTAO, BackgroundColor3=C.fundo3, Text=txt, TextColor3=C.texto, TextScaled=true})
    NOVO("UICorner",{Parent=BT, CornerRadius=UDim.new(8)})
    BT.MouseButton1Click:Connect(function() pcall(fn) end)
end
local function TEXTO(pai,t) NOVO("TextLabel",{Parent=pai, Size=UDim2.new(.94,0,.05,0), BackgroundTransparency=1, Text=t, TextColor3=C.texto2, TextScaled=true, TextXAlignment=Enum.TextXAlignment.Left}) end

-- ABA 1: MOVIMENTO
FUN_ACAO(PAG[1],"⚡ Velocidade 25",function() S.VEL=25 if hum then hum.WalkSpeed=25 end end)
FUN_ACAO(PAG[1],"⚡ Velocidade 50",function() S.VEL=50 if hum then hum.WalkSpeed=50 end end)
FUN_ACAO(PAG[1],"⚡ Velocidade Padrão",function() S.VEL=16 if hum then hum.WalkSpeed=16 end end)
FUN_TOGGLE(PAG[1],"🛑 NÃO VOLTAR AOS LUGARES","NAO_VOLTAR")

-- ABA 2: JOGADOR
FUN_TOGGLE(PAG[2],"🚨 LASER + LUZ NA CARTOLA 🎩","LASER_CABECA")
FUN_ACAO(PAG[2],"📏 TAMANHO PEQUENO",function() if char then char:ScaleTo(0.4) end end)
FUN_ACAO(PAG[2],"📏 TAMANHO NORMAL",function() if char then char:ScaleTo(1) end end)
FUN_ACAO(PAG[2],"🏠 GIGANTE (3 CASAS)",function() if char then char:ScaleTo(5.0) end end)
FUN_ACAO(PAG[2],"🌌 TAMANHO DEUS",function() if char then char:ScaleTo(25.0) end end)
FUN_TOGGLE(PAG[2],"👻 INVISIBILIDADE TOTAL","INVIS")

-- ABA 3: SEGURANÇA
FUN_TOGGLE(PAG[3],"🛡️ MODO DEUS TOTAL","DEUS")
FUN_TOGGLE(PAG[3],"👻 NoClip Paredes","NC")

-- ABA 4: TELEPORTE
FUN_ACAO(PAG[4],"📍 SALVAR POSIÇÃO 1",function() if hrp then S.P1=hrp.CFrame end end)
FUN_ACAO(PAG[4],"➡️ IR POSIÇÃO 1",function() if hrp and S.P1 then hrp.CFrame=S.P1 end end)

-- ABA 5: ITENS
FUN_TOGGLE(PAG[5],"📦 PEGAR ITENS PERTO","PEGAR_ITENS")

-- ABA 6: MÚSICAS
for _,m in pairs(MUSICAS) do FUN_ACAO(PAG[6], m[1], function() TOCAR_MUSICA(m[2]) end) end

-- ABA 7: CORES + RAINBOW
local function DEF_COR(hex)
    RAINBOW_ATIVO = false
    C.destaque = Color3.fromHex(hex)
    BOTAO_MENU.BackgroundColor3 = C.destaque
    TOPO.BackgroundColor3 = C.destaque
end
FUN_ACAO(PAG[7],"🔵 AZUL PADRÃO",function() DEF_COR("#4f46e5") end)
FUN_ACAO(PAG[7],"🟢 VERDE",function() DEF_COR("#22c55e") end)
FUN_ACAO(PAG[7],"🟣 ROXO",function() DEF_COR("#a855f7") end)
FUN_ACAO(PAG[7],"🔴 VERMELHO",function() DEF_COR("#ef4444") end)
FUN_ACAO(PAG[7],"🟡 OURO",function() DEF_COR("#f59e0b") end)
FUN_ACAO(PAG[7],"💗 ROSA",function() DEF_COR("#ec4899") end)
FUN_ACAO(PAG[7],"⚪ BRANCO",function() DEF_COR("#ffffff") end)
FUN_ACAO(PAG[7],"⚫ PRETO",function() DEF_COR("#090d16") end)
FUN_ACAO(PAG[7],"🟠 LARANJA",function() DEF_COR("#f97316") end)
FUN_ACAO(PAG[7],"🩵 CIANO",function() DEF_COR("#06b6d4") end)
FUN_ACAO(PAG[7],"🌈 RAINBOW ANIMADO",function() RAINBOW_ATIVO = true end)

-- ABA 8: TERROR
FUN_TOGGLE(PAG[8],"🌌 CÉU SANGRENTO","CEU_TERROR",function(est)
    if est then Lighting.Ambient = Color3.fromRGB(120,0,0) else Lighting.Ambient = OrgLighting.Ambient end
end)
FUN_TOGGLE(PAG[8],"🩸 PISOS VERMELHOS","CHAO_SANGUE")
FUN_TOGGLE(PAG[8],"🔥 INVOCAR FOGO","FOGO_MAPA")

-- ABA 9: GERENCIADOR DE SCRIPTS
TEXTO(PAG[9], "👑 EXECUTAR SCRIPTS:")
FUN_ACAO(PAG[9], "⚡ 99 NIGHTS", function() loadstring(game:HttpGet("https://raw.githubusercontent.com/VapeVoidware/VWExtra/main/NightsInTheForest.lua", true))() end)
FUN_ACAO(PAG[9], "⚡ NAMELESS ADMIN", function() loadstring(game:HttpGet("https://raw.githubusercontent.com/ltseverydayyou/Nameless-Admin/main/Source.lua", true))() end)
FUN_ACAO(PAG[9], "⚡ BLOX FRUITS", function() loadstring(game:HttpGet("https://raw.githubusercontent.com/tlredz/Scripts/refs/heads/main/main.luau", true))() end)
FUN_ACAO(PAG[9], "⚡ BROOKHAVEN (NOVO)", function() loadstring(game:HttpGet("https://ghacksx.zya.me/GhubXv16Protected"))() end)
FUN_ACAO(PAG[9], "⚡ HOSPITAL DE ANIMAIS", function() loadstring(game:HttpGet("https://gist.githubusercontent.com/NoxScriptsZeN/92555dca436989a077ed25b172d4bc78/raw"))() end)
FUN_ACAO(PAG[9], "⚡ INFINITE YIELD", function() loadstring(game:HttpGet('https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source', true))() end)

-- ABA 10-11
TEXTO(PAG[10],"⭐ RECOMENDADOS: Brookhaven RP, Blox Fruits, Escape Games")
TEXTO(PAG[11],"» Criador: Blenin | Versão: FINAL COMPLETA")

-- ABA 12: IA DE CONVERSA (SUPORTE)
local IA_CHAT_INPUT = NOVO("TextBox", {Parent = PAG[12], Size = TAM_BOTAO, BackgroundColor3 = C.fundo3, Text = "", PlaceholderText = "Converse com o suporte IA...", TextColor3 = C.texto, PlaceholderColor3 = C.texto2})
NOVO("UICorner", {Parent = IA_CHAT_INPUT, CornerRadius = UDim.new(8)})
local IA_CHAT_SEND = NOVO("TextButton", {Parent = PAG[12], Size = TAM_BOTAO, BackgroundColor3 = C.destaque, Text = "ENVIAR MENSAGEM", TextColor3 = C.texto})
NOVO("UICorner", {Parent = IA_CHAT_SEND, CornerRadius = UDim.new(8)})
IA_CHAT_SEND.MouseButton1Click:Connect(function()
    NOTIFICAR("IA Suporte: Entendido. Como posso ajudar melhor?", C.destaque)
end)

-- ABA 13: IA DE EXECUÇÃO (INTERPRETAÇÃO DE COMANDOS)
local IA_CMD_INPUT = NOVO("TextBox", {Parent = PAG[13], Size = TAM_BOTAO, BackgroundColor3 = C.fundo3, Text = "", PlaceholderText = "Ex: 'ativar god mode', 'ficar invisível'", TextColor3 = C.texto, PlaceholderColor3 = C.texto2})
NOVO("UICorner", {Parent = IA_CMD_INPUT, CornerRadius = UDim.new(8)})
local IA_CMD_RUN = NOVO("TextButton", {Parent = PAG[13], Size = TAM_BOTAO, BackgroundColor3 = C.destaque, Text = "PROCESSAR COMANDO", TextColor3 = C.texto})
NOVO("UICorner", {Parent = IA_CMD_RUN, CornerRadius = UDim.new(8)})
IA_CMD_RUN.MouseButton1Click:Connect(function()
    local t = IA_CMD_INPUT.Text:lower()
    if t:find("god") or t:find("deus") then S.DEUS = true NOTIFICAR("IA: Modo Deus ativado!", C.ligado)
    elseif t:find("invisivel") then S.INVIS = true NOTIFICAR("IA: Invisibilidade ativada!", C.ligado)
    elseif t:find("velocidade") then S.VEL = 50; hum.WalkSpeed = 50 NOTIFICAR("IA: Velocidade máxima!", C.ligado)
    elseif t:find("loadstring") or t:find("executar") then 
        local s, r = pcall(function() loadstring(t)() end)
        if s then NOTIFICAR("IA: Script executado!", C.ligado) else NOTIFICAR("IA: Falha na execução.", C.erro) end
    else NOTIFICAR("IA: Comando não identificado no script.", C.erro) end
end)

NOTIFICAR("🎩 CARTOLA HUB CARREGADO!", C.ligado)
