-- PAINEL UNICO: ESP 2D + FOV + FREECAM
-- LocalScript em StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local ESPAtivo = false
local TracerAtivo = false
local Desenhos = {}
local FreecamAtiva = false

-- GUI PRINCIPAL
local GUI = Instance.new("ScreenGui")
GUI.Name = "Painel_Unico"
GUI.IgnoreGuiInset = true
GUI.ResetOnSpawn = false
GUI.DisplayOrder = 50
GUI.Parent = LocalPlayer:WaitForChild("PlayerGui")

local Menu = Instance.new("Frame")
Menu.Name = "PainelPrincipal"
Menu.Size = UDim2.fromOffset(270, 390)
Menu.Position = UDim2.new(0, 18, 0.5, -195)
Menu.BackgroundColor3 = Color3.fromRGB(18, 18, 23)
Menu.BorderSizePixel = 0
Menu.Active = true
Menu.Parent = GUI
Instance.new("UICorner", Menu).CornerRadius = UDim.new(0, 12)

local menuStroke = Instance.new("UIStroke", Menu)
menuStroke.Color = Color3.fromRGB(155, 35, 35)
menuStroke.Thickness = 1.5

local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 42)
Header.BackgroundColor3 = Color3.fromRGB(28, 28, 35)
Header.BorderSizePixel = 0
Header.Parent = Menu
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 12)

local Titulo = Instance.new("TextLabel")
Titulo.Size = UDim2.new(1, -78, 1, 0)
Titulo.Position = UDim2.fromOffset(12, 0)
Titulo.BackgroundTransparency = 1
Titulo.Text = "PAINEL • FIVEM"
Titulo.TextColor3 = Color3.new(1, 1, 1)
Titulo.Font = Enum.Font.GothamBold
Titulo.TextSize = 15
Titulo.TextXAlignment = Enum.TextXAlignment.Left
Titulo.Parent = Header

local minimizar = Instance.new("TextButton")
minimizar.Size = UDim2.fromOffset(28, 26)
minimizar.Position = UDim2.new(1, -66, 0, 8)
minimizar.Text = "—"
minimizar.TextColor3 = Color3.new(1, 1, 1)
minimizar.BackgroundColor3 = Color3.fromRGB(65, 65, 72)
minimizar.Font = Enum.Font.GothamBold
minimizar.TextSize = 16
minimizar.Parent = Header
Instance.new("UICorner", minimizar).CornerRadius = UDim.new(0, 6)

local fecharPainel = Instance.new("TextButton")
fecharPainel.Size = UDim2.fromOffset(28, 26)
fecharPainel.Position = UDim2.new(1, -34, 0, 8)
fecharPainel.Text = "X"
fecharPainel.TextColor3 = Color3.new(1, 1, 1)
fecharPainel.BackgroundColor3 = Color3.fromRGB(140, 30, 35)
fecharPainel.Font = Enum.Font.GothamBold
fecharPainel.TextSize = 13
fecharPainel.Parent = Header
Instance.new("UICorner", fecharPainel).CornerRadius = UDim.new(0, 6)

local Conteudo = Instance.new("ScrollingFrame")
Conteudo.Name = "Opcoes"
Conteudo.Position = UDim2.fromOffset(8, 50)
Conteudo.Size = UDim2.new(1, -16, 1, -58)
Conteudo.BackgroundTransparency = 1
Conteudo.BorderSizePixel = 0
Conteudo.ScrollBarThickness = 4
Conteudo.CanvasSize = UDim2.new()
Conteudo.AutomaticCanvasSize = Enum.AutomaticSize.Y
Conteudo.ScrollingDirection = Enum.ScrollingDirection.Y
Conteudo.Parent = Menu

local lista = Instance.new("UIListLayout", Conteudo)
lista.Padding = UDim.new(0, 7)
lista.SortOrder = Enum.SortOrder.LayoutOrder

local padding = Instance.new("UIPadding", Conteudo)
padding.PaddingBottom = UDim.new(0, 8)
padding.PaddingTop = UDim.new(0, 2)

local function Secao(texto, ordem)
    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1, -4, 0, 24)
    l.BackgroundTransparency = 1
    l.Text = texto
    l.TextColor3 = Color3.fromRGB(235, 90, 90)
    l.Font = Enum.Font.GothamBold
    l.TextSize = 12
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.LayoutOrder = ordem
    l.Parent = Conteudo
    return l
end

local function BotaoPainel(texto, ordem, cor)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -4, 0, 36)
    b.BackgroundColor3 = cor or Color3.fromRGB(130, 35, 35)
    b.Text = texto
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 13
    b.LayoutOrder = ordem
    b.Parent = Conteudo
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 7)
    return b
end

-- ARRASTAR COM MOUSE OU TOQUE
local arrastando = false
local inicioArrasto
local posInicio

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        arrastando = true
        inicioArrasto = input.Position
        posInicio = Menu.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if arrastando and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local d = input.Position - inicioArrasto
        Menu.Position = UDim2.new(
            posInicio.X.Scale,
            posInicio.X.Offset + d.X,
            posInicio.Y.Scale,
            posInicio.Y.Offset + d.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        arrastando = false
    end
end)

-- MINIMIZAR E REABRIR
local minimizado = false

minimizar.MouseButton1Click:Connect(function()
    minimizado = not minimizado
    Conteudo.Visible = not minimizado
    Menu.Size = minimizado
        and UDim2.fromOffset(270, 42)
        or UDim2.fromOffset(270, 390)
    minimizar.Text = minimizado and "+" or "—"
end)

local Reabrir = Instance.new("TextButton")
Reabrir.Name = "ReabrirPainel"
Reabrir.Size = UDim2.fromOffset(48, 42)
Reabrir.Position = UDim2.fromOffset(10, 10)
Reabrir.BackgroundColor3 = Color3.fromRGB(140, 30, 35)
Reabrir.Text = "MENU"
Reabrir.TextColor3 = Color3.new(1, 1, 1)
Reabrir.Font = Enum.Font.GothamBold
Reabrir.TextSize = 12
Reabrir.Visible = false
Reabrir.Parent = GUI
Instance.new("UICorner", Reabrir).CornerRadius = UDim.new(0, 8)

fecharPainel.MouseButton1Click:Connect(function()
    Menu.Visible = false
    Reabrir.Visible = true
end)

Reabrir.MouseButton1Click:Connect(function()
    Menu.Visible = true
    Reabrir.Visible = false
end)

-- AJUSTE PARA PC E MOBILE
local function AjustarTela()
    local cam = workspace.CurrentCamera
    if not cam then return end

    local v = cam.ViewportSize
    local largura = math.clamp(v.X - 20, 230, 290)
    local altura = math.clamp(v.Y - 30, 260, 430)

    Menu.Size = UDim2.fromOffset(
        largura,
        minimizado and 42 or altura
    )

    Menu.Position = UDim2.new(
        0, 10,
        0.5,
        -(minimizado and 21 or altura / 2)
    )
end

workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(AjustarTela)

if workspace.CurrentCamera then
    workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(AjustarTela)
end

AjustarTela()

-- BOTOES ESP
Secao("ESP 2D", 1)

local BotaoESP = BotaoPainel("BOX: OFF", 2)
local BotaoTracer = BotaoPainel("TRACER: OFF", 3)

-- ELEMENTOS VISUAIS
local function Criar(player)
    if player == LocalPlayer or Desenhos[player] then
        return
    end

    local pasta = Instance.new("Frame")
    pasta.Name = "Visual_" .. player.UserId
    pasta.Size = UDim2.fromScale(1, 1)
    pasta.BackgroundTransparency = 1
    pasta.BorderSizePixel = 0
    pasta.Parent = GUI

    local caixa = Instance.new("Frame")
    caixa.BackgroundTransparency = 1
    caixa.BorderSizePixel = 0
    caixa.Visible = false
    caixa.Parent = pasta

    local borda = Instance.new("UIStroke")
    borda.Color = Color3.fromRGB(255, 255, 255)
    borda.Thickness = 1.5
    borda.Parent = caixa

    local fundoVida = Instance.new("Frame")
    fundoVida.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    fundoVida.BorderSizePixel = 0
    fundoVida.Visible = false
    fundoVida.Parent = pasta

    local vida = Instance.new("Frame")
    vida.AnchorPoint = Vector2.new(0, 1)
    vida.Position = UDim2.fromScale(0, 1)
    vida.Size = UDim2.fromScale(1, 1)
    vida.BackgroundColor3 = Color3.fromRGB(0, 255, 70)
    vida.BorderSizePixel = 0
    vida.Parent = fundoVida

    local distancia = Instance.new("TextLabel")
    distancia.BackgroundTransparency = 1
    distancia.Size = UDim2.fromOffset(130, 20)
    distancia.AnchorPoint = Vector2.new(0.5, 0)
    distancia.TextColor3 = Color3.fromRGB(255, 255, 255)
    distancia.TextStrokeTransparency = 0
    distancia.Font = Enum.Font.GothamBold
    distancia.TextSize = 13
    distancia.Visible = false
    distancia.Parent = pasta

    local linha = Instance.new("Frame")
    linha.AnchorPoint = Vector2.new(0.5, 0.5)
    linha.BorderSizePixel = 0
    linha.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    linha.Size = UDim2.fromOffset(0, 1)
    linha.Visible = false
    linha.Parent = pasta

    Desenhos[player] = {
        Pasta = pasta,
        Caixa = caixa,
        FundoVida = fundoVida,
        Vida = vida,
        Distancia = distancia,
        Linha = linha
    }
end

local function Remover(player)
    if Desenhos[player] then
        Desenhos[player].Pasta:Destroy()
        Desenhos[player] = nil
    end
end

local function OcultarTudo(dados)
    dados.Caixa.Visible = false
    dados.FundoVida.Visible = false
    dados.Distancia.Visible = false
    dados.Linha.Visible = false
end

local function Atualizar(player, dados)
    local character = player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if not character or not humanoid or not root or humanoid.Health <= 0 then
        OcultarTudo(dados)
        return
    end

    local localChar = LocalPlayer.Character
    local localRoot = localChar and localChar:FindFirstChild("HumanoidRootPart")

    if not localRoot then
        OcultarTudo(dados)
        return
    end

    local boxCFrame, boxSize = character:GetBoundingBox()
    local metade = boxSize / 2

    local pontos = {
        Vector3.new(-metade.X, -metade.Y, -metade.Z),
        Vector3.new(-metade.X, -metade.Y, metade.Z),
        Vector3.new(-metade.X, metade.Y, -metade.Z),
        Vector3.new(-metade.X, metade.Y, metade.Z),
        Vector3.new(metade.X, -metade.Y, -metade.Z),
        Vector3.new(metade.X, -metade.Y, metade.Z),
        Vector3.new(metade.X, metade.Y, -metade.Z),
        Vector3.new(metade.X, metade.Y, metade.Z)
    }

    local minX, minY = math.huge, math.huge
    local maxX, maxY = -math.huge, -math.huge
    local encontrou = false

    for _, ponto in ipairs(pontos) do
        local mundo = boxCFrame:PointToWorldSpace(ponto)
        local tela = Camera:WorldToViewportPoint(mundo)

        if tela.Z > 0 then
            encontrou = true
            minX = math.min(minX, tela.X)
            minY = math.min(minY, tela.Y)
            maxX = math.max(maxX, tela.X)
            maxY = math.max(maxY, tela.Y)
        end
    end

    if not encontrou then
        OcultarTudo(dados)
        return
    end

    local largura = maxX - minX
    local altura = maxY - minY

    if largura < 2 or altura < 2 then
        OcultarTudo(dados)
        return
    end

    dados.Caixa.Position = UDim2.fromOffset(minX, minY)
    dados.Caixa.Size = UDim2.fromOffset(largura, altura)
    dados.Caixa.Visible = ESPAtivo

    dados.FundoVida.Position = UDim2.fromOffset(minX - 9, minY)
    dados.FundoVida.Size = UDim2.fromOffset(5, altura)
    dados.FundoVida.Visible = ESPAtivo

    local porcentagem = math.clamp(
        humanoid.Health / math.max(humanoid.MaxHealth, 1),
        0,
        1
    )

    dados.Vida.Size = UDim2.fromScale(1, porcentagem)

    if porcentagem > 0.5 then
        dados.Vida.BackgroundColor3 = Color3.fromRGB(0, 255, 70)
    elseif porcentagem > 0.25 then
        dados.Vida.BackgroundColor3 = Color3.fromRGB(255, 200, 0)
    else
        dados.Vida.BackgroundColor3 = Color3.fromRGB(255, 40, 40)
    end

    local studs = (localRoot.Position - root.Position).Magnitude
    local metros = math.floor(studs * 0.28)

    dados.Distancia.Text = metros .. " m"
    dados.Distancia.Position = UDim2.fromOffset(
        minX + largura / 2,
        maxY + 3
    )
    dados.Distancia.Visible = ESPAtivo

    if TracerAtivo then
        local inicio = Vector2.new(Camera.ViewportSize.X / 2, 0)
        local destino = Vector2.new(minX + largura / 2, minY)
        local meio = (inicio + destino) / 2
        local delta = destino - inicio

        dados.Linha.Position = UDim2.fromOffset(meio.X, meio.Y)
        dados.Linha.Size = UDim2.fromOffset(delta.Magnitude, 1)
        dados.Linha.Rotation = math.deg(math.atan2(delta.Y, delta.X))
        dados.Linha.Visible = true
    else
        dados.Linha.Visible = false
    end
end

BotaoESP.MouseButton1Click:Connect(function()
    ESPAtivo = not ESPAtivo
    BotaoESP.Text = ESPAtivo and "BOX: ON" or "BOX: OFF"
    BotaoESP.BackgroundColor3 = ESPAtivo
        and Color3.fromRGB(20, 145, 65)
        or Color3.fromRGB(150, 35, 35)
end)

BotaoTracer.MouseButton1Click:Connect(function()
    TracerAtivo = not TracerAtivo
    BotaoTracer.Text = TracerAtivo and "TRACER: ON" or "TRACER: OFF"
    BotaoTracer.BackgroundColor3 = TracerAtivo
        and Color3.fromRGB(20, 145, 65)
        or Color3.fromRGB(150, 35, 35)
end)

local function Conectar(player)
    Criar(player)

    player.CharacterAdded:Connect(function()
        task.wait(0.5)
        if not Desenhos[player] then
            Criar(player)
        end
    end)
end

for _, player in ipairs(Players:GetPlayers()) do
    Conectar(player)
end

Players.PlayerAdded:Connect(Conectar)
Players.PlayerRemoving:Connect(Remover)

RunService:BindToRenderStep(
    "FiveM2D_Atualizacao",
    Enum.RenderPriority.Camera.Value + 1,
    function()
        Camera = workspace.CurrentCamera

        if not Camera then return end

        for player, dados in pairs(Desenhos) do
            Atualizar(player, dados)
        end
    end
)

-- FOV
local Player = LocalPlayer
local Enabled = false
local FOVSize = 150
local Target = nil

Secao("FOV", 4)

local Toggle = BotaoPainel("FOV: DESATIVADO", 5)

local SizeLabel = Instance.new("TextLabel")
SizeLabel.Size = UDim2.new(1, -4, 0, 24)
SizeLabel.BackgroundTransparency = 1
SizeLabel.TextColor3 = Color3.new(1, 1, 1)
SizeLabel.Font = Enum.Font.Gotham
SizeLabel.TextSize = 12
SizeLabel.LayoutOrder = 6
SizeLabel.Parent = Conteudo

local controlesFOV = Instance.new("Frame")
controlesFOV.Size = UDim2.new(1, -4, 0, 34)
controlesFOV.BackgroundTransparency = 1
controlesFOV.LayoutOrder = 7
controlesFOV.Parent = Conteudo

local Minus = Instance.new("TextButton")
Minus.Size = UDim2.new(0.48, 0, 1, 0)
Minus.Text = "DIMINUIR  −"
Minus.Parent = controlesFOV

local Plus = Instance.new("TextButton")
Plus.Size = UDim2.new(0.48, 0, 1, 0)
Plus.Position = UDim2.new(0.52, 0, 0, 0)
Plus.Text = "AUMENTAR  +"
Plus.Parent = controlesFOV

for _, b in ipairs({Minus, Plus}) do
    b.BackgroundColor3 = Color3.fromRGB(65, 65, 75)
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 11
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
end

local Circle = Instance.new("Frame")
Circle.Name = "FOVCircle"
Circle.AnchorPoint = Vector2.new(0.5, 0.5)
Circle.Position = UDim2.fromScale(0.5, 0.5)
Circle.Size = UDim2.fromOffset(FOVSize * 2, FOVSize * 2)
Circle.BackgroundTransparency = 1
Circle.Visible = false
Circle.Parent = GUI
Instance.new("UICorner", Circle).CornerRadius = UDim.new(1, 0)

local CircleStroke = Instance.new("UIStroke")
CircleStroke.Color = Color3.fromRGB(190, 50, 255)
CircleStroke.Thickness = 2
CircleStroke.Parent = Circle

local function UpdateSize()
    Circle.Size = UDim2.fromOffset(FOVSize * 2, FOVSize * 2)
    SizeLabel.Text = "TAMANHO FOV: " .. FOVSize
end

UpdateSize()

Toggle.MouseButton1Click:Connect(function()
    Enabled = not Enabled
    Toggle.Text = Enabled and "FOV: ATIVADO" or "FOV: DESATIVADO"
    Toggle.BackgroundColor3 = Enabled
        and Color3.fromRGB(35, 130, 65)
        or Color3.fromRGB(130, 35, 35)

    Circle.Visible = Enabled
    Target = nil
end)

Plus.MouseButton1Click:Connect(function()
    FOVSize = math.clamp(FOVSize + 10, 50, 500)
    UpdateSize()
end)

Minus.MouseButton1Click:Connect(function()
    FOVSize = math.clamp(FOVSize - 10, 50, 500)
    UpdateSize()
end)

-- Seleciona o jogador mais próximo do centro do FOV
RunService.RenderStepped:Connect(function()
    Camera = workspace.CurrentCamera
    if not Camera then return end

    local Center = Camera.ViewportSize / 2
    Circle.Position = UDim2.fromOffset(Center.X, Center.Y)

    if not Enabled or FreecamAtiva then
        Target = nil
        return
    end

    local ClosestDistance = FOVSize
    local ClosestTarget = nil

    for _, OtherPlayer in ipairs(Players:GetPlayers()) do
        if OtherPlayer ~= Player then
            local Character = OtherPlayer.Character
            local Head = Character and Character:FindFirstChild("Head")
            local Humanoid = Character and Character:FindFirstChildOfClass("Humanoid")

            if Head and Humanoid and Humanoid.Health > 0 then
                local Position, OnScreen =
                    Camera:WorldToViewportPoint(Head.Position)

                if OnScreen and Position.Z > 0 then
                    local Distance = (
                        Vector2.new(Position.X, Position.Y) - Center
                    ).Magnitude

                    if Distance <= ClosestDistance then
                        ClosestDistance = Distance
                        ClosestTarget = Head
                    end
                end
            end
        end
    end

    Target = ClosestTarget

    if Target and Target.Parent then
        local CurrentCFrame = Camera.CFrame
        local Goal = CFrame.lookAt(
            CurrentCFrame.Position,
            Target.Position
        )

        Camera.CFrame = CurrentCFrame:Lerp(Goal, 0.18)
    end
end)

-- ==========================================
-- FREECAM INTEGRADA AO MESMO PAINEL
-- Atalho: SHIFT + P | Movimento: WASD
-- Subir: ESPACO | Descer: CTRL | Girar: mouse
-- Shift acelera | Q/E inclina a camera
-- ==========================================

local FreecamConexao = nil
local FreecamPosicao = nil
local FreecamYaw = 0
local FreecamPitch = 0
local FreecamRoll = 0
local FreecamVelocidade = 35
local FreecamVelocidadeRapida = 100
local FreecamSensibilidade = 0.0025
local FreecamGiro = math.rad(65)
local FreecamTransparencias = {}
local FreecamMovimentoSalvo = nil

Secao("FREECAM", 8)
local BotaoFreecam = BotaoPainel("FREECAM: DESATIVADA", 9)

local function AtualizarBotaoFreecam()
    if FreecamAtiva then
        BotaoFreecam.Text = "FREECAM: ATIVADA"
        BotaoFreecam.BackgroundColor3 = Color3.fromRGB(20, 145, 65)
    else
        BotaoFreecam.Text = "FREECAM: DESATIVADA"
        BotaoFreecam.BackgroundColor3 = Color3.fromRGB(150, 35, 35)
    end
end

local function FreecamEsconderPersonagem()
    local personagem = LocalPlayer.Character
    if not personagem then return end
    FreecamTransparencias = {}
    for _, objeto in ipairs(personagem:GetDescendants()) do
        if objeto:IsA("BasePart") then
            FreecamTransparencias[objeto] = objeto.LocalTransparencyModifier
            objeto.LocalTransparencyModifier = 1
        end
    end
end

local function FreecamMostrarPersonagem()
    for objeto, transparencia in pairs(FreecamTransparencias) do
        if objeto and objeto.Parent then
            objeto.LocalTransparencyModifier = transparencia
        end
    end
    FreecamTransparencias = {}
end

local function FreecamPararPersonagem()
    local personagem = LocalPlayer.Character
    local humanoid = personagem and personagem:FindFirstChildOfClass("Humanoid")
    if not humanoid then return end

    FreecamMovimentoSalvo = {
        Humanoid = humanoid,
        WalkSpeed = humanoid.WalkSpeed,
        JumpPower = humanoid.JumpPower,
        JumpHeight = humanoid.JumpHeight,
        AutoRotate = humanoid.AutoRotate
    }

    humanoid.WalkSpeed = 0
    humanoid.JumpPower = 0
    humanoid.JumpHeight = 0
    humanoid.AutoRotate = false

    local root = personagem:FindFirstChild("HumanoidRootPart")
    if root then
        root.AssemblyLinearVelocity = Vector3.zero
        root.AssemblyAngularVelocity = Vector3.zero
    end
end

local function FreecamRestaurarMovimento()
    if not FreecamMovimentoSalvo then return end
    local dados = FreecamMovimentoSalvo
    FreecamMovimentoSalvo = nil
    local humanoid = dados.Humanoid
    if humanoid and humanoid.Parent then
        humanoid.WalkSpeed = dados.WalkSpeed
        humanoid.JumpPower = dados.JumpPower
        humanoid.JumpHeight = dados.JumpHeight
        humanoid.AutoRotate = dados.AutoRotate
    end
end

local function FreecamRestaurarCamera()
    local camera = workspace.CurrentCamera
    if not camera then return end
    camera.CameraType = Enum.CameraType.Custom
    local personagem = LocalPlayer.Character
    local humanoid = personagem and personagem:FindFirstChildOfClass("Humanoid")
    if humanoid then camera.CameraSubject = humanoid end
    UserInputService.MouseBehavior = Enum.MouseBehavior.Default
    UserInputService.MouseIconEnabled = true
end

local function DesativarFreecam()
    if not FreecamAtiva then return end
    FreecamAtiva = false
    if FreecamConexao then
        FreecamConexao:Disconnect()
        FreecamConexao = nil
    end
    FreecamMostrarPersonagem()
    FreecamRestaurarMovimento()
    FreecamRestaurarCamera()
    AtualizarBotaoFreecam()
end

local function AtivarFreecam()
    if FreecamAtiva then return end
    local camera = workspace.CurrentCamera
    if not camera then return end

    FreecamAtiva = true
    local cf = camera.CFrame
    FreecamPosicao = cf.Position
    local look = cf.LookVector
    FreecamYaw = math.atan2(-look.X, -look.Z)
    FreecamPitch = math.asin(math.clamp(look.Y, -1, 1))
    FreecamRoll = 0

    FreecamEsconderPersonagem()
    FreecamPararPersonagem()
    camera.CameraType = Enum.CameraType.Scriptable
    UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter
    UserInputService.MouseIconEnabled = false
    AtualizarBotaoFreecam()

    FreecamConexao = RunService.RenderStepped:Connect(function(dt)
        if not FreecamAtiva then return end
        camera = workspace.CurrentCamera
        if not camera then return end

        local delta = UserInputService:GetMouseDelta()
        FreecamYaw -= delta.X * FreecamSensibilidade
        FreecamPitch = math.clamp(
            FreecamPitch - delta.Y * FreecamSensibilidade,
            math.rad(-89), math.rad(89)
        )

        if UserInputService:IsKeyDown(Enum.KeyCode.Q) then
            FreecamRoll += FreecamGiro * dt
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.E) then
            FreecamRoll -= FreecamGiro * dt
        end

        local velocidade = FreecamVelocidade
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift)
        or UserInputService:IsKeyDown(Enum.KeyCode.RightShift) then
            velocidade = FreecamVelocidadeRapida
        end

        local frente = Vector3.new(-math.sin(FreecamYaw), 0, -math.cos(FreecamYaw))
        local direita = Vector3.new(math.cos(FreecamYaw), 0, -math.sin(FreecamYaw))
        local movimento = Vector3.zero

        if UserInputService:IsKeyDown(Enum.KeyCode.W) then movimento += frente end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then movimento -= frente end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then movimento += direita end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then movimento -= direita end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then movimento += Vector3.yAxis end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl)
        or UserInputService:IsKeyDown(Enum.KeyCode.RightControl) then
            movimento -= Vector3.yAxis
        end

        if movimento.Magnitude > 0 then
            FreecamPosicao += movimento.Unit * velocidade * dt
        end

        camera.CameraType = Enum.CameraType.Scriptable
        camera.CFrame = CFrame.new(FreecamPosicao)
            * CFrame.Angles(0, FreecamYaw, 0)
            * CFrame.Angles(FreecamPitch, 0, 0)
            * CFrame.Angles(0, 0, FreecamRoll)
    end)
end

local function AlternarFreecam()
    if FreecamAtiva then DesativarFreecam() else AtivarFreecam() end
end

BotaoFreecam.MouseButton1Click:Connect(AlternarFreecam)

UserInputService.InputBegan:Connect(function(input, processado)
    if processado then return end
    if input.KeyCode == Enum.KeyCode.P
    and (UserInputService:IsKeyDown(Enum.KeyCode.LeftShift)
    or UserInputService:IsKeyDown(Enum.KeyCode.RightShift)) then
        AlternarFreecam()
    end
end)

LocalPlayer.CharacterAdded:Connect(function()
    if FreecamAtiva then DesativarFreecam() end
end)

AtualizarBotaoFreecam()
