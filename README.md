-- FIVE M 2D | BOX + VIDA + DISTANCIA + TRACER
-- LocalScript
-- StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local ESPAtivo = false
local TracerAtivo = false
local Desenhos = {}

-- GUI
-- PAINEL UNICO RESPONSIVO
local UserInputService = game:GetService("UserInputService")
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
Titulo.TextColor3 = Color3.new(1,1,1)
Titulo.Font = Enum.Font.GothamBold
Titulo.TextSize = 15
Titulo.TextXAlignment = Enum.TextXAlignment.Left
Titulo.Parent = Header

local minimizar = Instance.new("TextButton")
minimizar.Size = UDim2.fromOffset(28, 26)
minimizar.Position = UDim2.new(1, -66, 0, 8)
minimizar.Text = "—"
minimizar.TextColor3 = Color3.new(1,1,1)
minimizar.BackgroundColor3 = Color3.fromRGB(65,65,72)
minimizar.Font = Enum.Font.GothamBold
minimizar.TextSize = 16
minimizar.Parent = Header
Instance.new("UICorner", minimizar).CornerRadius = UDim.new(0,6)

local fecharPainel = Instance.new("TextButton")
fecharPainel.Size = UDim2.fromOffset(28, 26)
fecharPainel.Position = UDim2.new(1, -34, 0, 8)
fecharPainel.Text = "X"
fecharPainel.TextColor3 = Color3.new(1,1,1)
fecharPainel.BackgroundColor3 = Color3.fromRGB(140,30,35)
fecharPainel.Font = Enum.Font.GothamBold
fecharPainel.TextSize = 13
fecharPainel.Parent = Header
Instance.new("UICorner", fecharPainel).CornerRadius = UDim.new(0,6)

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
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 13
    b.LayoutOrder = ordem
    b.Parent = Conteudo
    Instance.new("UICorner", b).CornerRadius = UDim.new(0,7)
    return b
end

local arrastando, inicioArrasto, posInicio
Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        arrastando = true
        inicioArrasto = input.Position
        posInicio = Menu.Position
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if arrastando and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local d = input.Position - inicioArrasto
        Menu.Position = UDim2.new(posInicio.X.Scale, posInicio.X.Offset + d.X, posInicio.Y.Scale, posInicio.Y.Offset + d.Y)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        arrastando = false
    end
end)

local minimizado = false
minimizar.MouseButton1Click:Connect(function()
    minimizado = not minimizado
    Conteudo.Visible = not minimizado
    Menu.Size = minimizado and UDim2.fromOffset(270, 42) or UDim2.fromOffset(270, 390)
    minimizar.Text = minimizado and "+" or "—"
end)
fecharPainel.MouseButton1Click:Connect(function() Menu.Visible = false end)

local function AjustarTela()
    local cam = workspace.CurrentCamera
    if not cam then return end
    local v = cam.ViewportSize
    local largura = math.clamp(v.X - 20, 230, 290)
    local altura = math.clamp(v.Y - 30, 260, 430)
    Menu.Size = UDim2.fromOffset(largura, minimizado and 42 or altura)
    Menu.Position = UDim2.new(0, 10, 0.5, -(minimizado and 21 or altura/2))
end
workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(AjustarTela)
if workspace.CurrentCamera then workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(AjustarTela) end
AjustarTela()

Secao("ESP 2D", 1)
local BotaoESP = BotaoPainel("BOX: OFF", 2)
local BotaoTracer = BotaoPainel("TRACER: OFF", 3)

-- ELEMENTOS VISUAIS
local function Criar(player)
    if player == LocalPlayer or Desenhos[player] then return end

    local pasta = Instance.new("Folder")
    pasta.Name = "Visual_" .. player.UserId
    pasta.Parent = GUI

    -- CAIXA
    local caixa = Instance.new("Frame")
    caixa.BackgroundTransparency = 1
    caixa.BorderSizePixel = 0
    caixa.Visible = false
    caixa.Parent = pasta

    local borda = Instance.new("UIStroke")
    borda.Color = Color3.fromRGB(255,255,255)
    borda.Thickness = 1.5
    borda.Parent = caixa

    -- FUNDO DA VIDA
    local fundoVida = Instance.new("Frame")
    fundoVida.BackgroundColor3 = Color3.fromRGB(30,30,30)
    fundoVida.BorderSizePixel = 0
    fundoVida.Visible = false
    fundoVida.Parent = pasta

    local vida = Instance.new("Frame")
    vida.AnchorPoint = Vector2.new(0,1)
    vida.Position = UDim2.fromScale(0,1)
    vida.Size = UDim2.fromScale(1,1)
    vida.BackgroundColor3 = Color3.fromRGB(0,255,70)
    vida.BorderSizePixel = 0
    vida.Parent = fundoVida

    -- DISTÂNCIA
    local distancia = Instance.new("TextLabel")
    distancia.BackgroundTransparency = 1
    distancia.Size = UDim2.fromOffset(130,20)
    distancia.AnchorPoint = Vector2.new(0.5,0)
    distancia.TextColor3 = Color3.fromRGB(255,255,255)
    distancia.TextStrokeTransparency = 0
    distancia.Font = Enum.Font.GothamBold
    distancia.TextSize = 13
    distancia.Visible = false
    distancia.Parent = pasta

    -- TRACER
    local linha = Instance.new("Frame")
    linha.AnchorPoint = Vector2.new(0.5,0.5)
    linha.BorderSizePixel = 0
    linha.BackgroundColor3 = Color3.fromRGB(255,255,255)
    linha.Size = UDim2.fromOffset(0,1)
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

-- CALCULAR CAIXA PELO TAMANHO REAL DO PERSONAGEM
local function Atualizar(player, dados)
    local character = player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if not character or not humanoid or not root or humanoid.Health <= 0 then
        dados.Caixa.Visible = false
        dados.FundoVida.Visible = false
        dados.Distancia.Visible = false
        dados.Linha.Visible = false
        return
    end

    local localChar = LocalPlayer.Character
    local localRoot = localChar and localChar:FindFirstChild("HumanoidRootPart")

    if not localRoot then
        dados.Caixa.Visible = false
        dados.FundoVida.Visible = false
        dados.Distancia.Visible = false
        dados.Linha.Visible = false
        return
    end

    local boxCFrame, boxSize = character:GetBoundingBox()
    local metade = boxSize / 2

    local pontos = {
        Vector3.new(-metade.X,-metade.Y,-metade.Z),
        Vector3.new(-metade.X,-metade.Y, metade.Z),
        Vector3.new(-metade.X, metade.Y,-metade.Z),
        Vector3.new(-metade.X, metade.Y, metade.Z),
        Vector3.new(metade.X,-metade.Y,-metade.Z),
        Vector3.new(metade.X,-metade.Y, metade.Z),
        Vector3.new(metade.X, metade.Y,-metade.Z),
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
            minX = math.min(minX,tela.X)
            minY = math.min(minY,tela.Y)
            maxX = math.max(maxX,tela.X)
            maxY = math.max(maxY,tela.Y)
        end
    end

    if not encontrou or root.Position.Z == math.huge then
        dados.Caixa.Visible = false
        dados.FundoVida.Visible = false
        dados.Distancia.Visible = false
        dados.Linha.Visible = false
        return
    end

    local largura = maxX-minX
    local altura = maxY-minY

    if largura < 2 or altura < 2 then
        dados.Caixa.Visible = false
        dados.FundoVida.Visible = false
        dados.Distancia.Visible = false
        dados.Linha.Visible = false
        return
    end

    -- BOX
    dados.Caixa.Position = UDim2.fromOffset(minX,minY)
    dados.Caixa.Size = UDim2.fromOffset(largura,altura)
    dados.Caixa.Visible = ESPAtivo

    -- VIDA
    dados.FundoVida.Position = UDim2.fromOffset(minX-9,minY)
    dados.FundoVida.Size = UDim2.fromOffset(5,altura)
    dados.FundoVida.Visible = ESPAtivo

    local porcentagem = math.clamp(
        humanoid.Health / math.max(humanoid.MaxHealth,1),
        0,1
    )

    dados.Vida.Size = UDim2.fromScale(1,porcentagem)

    if porcentagem > 0.5 then
        dados.Vida.BackgroundColor3 = Color3.fromRGB(0,255,70)
    elseif porcentagem > 0.25 then
        dados.Vida.BackgroundColor3 = Color3.fromRGB(255,200,0)
    else
        dados.Vida.BackgroundColor3 = Color3.fromRGB(255,40,40)
    end

    -- DISTÂNCIA ABAIXO DA CAIXA
    local studs = (localRoot.Position-root.Position).Magnitude
    local metros = math.floor(studs * 0.28)

    dados.Distancia.Text = metros .. " m"
    dados.Distancia.Position = UDim2.fromOffset(
        minX + largura/2,
        maxY + 3
    )
    dados.Distancia.Visible = ESPAtivo

    -- TRACER DO TOPO DA TELA ATÉ O JOGADOR
    if TracerAtivo then
        local inicio = Vector2.new(Camera.ViewportSize.X/2,0)
        local destino = Vector2.new(minX+largura/2,minY)

        local meio = (inicio+destino)/2
        local delta = destino-inicio

        dados.Linha.Position = UDim2.fromOffset(meio.X,meio.Y)
        dados.Linha.Size = UDim2.fromOffset(delta.Magnitude,1)
        dados.Linha.Rotation = math.deg(
            math.atan2(delta.Y,delta.X)
        )
        dados.Linha.Visible = true
    else
        dados.Linha.Visible = false
    end
end

-- BOTÃO BOX
BotaoESP.MouseButton1Click:Connect(function()
    ESPAtivo = not ESPAtivo

    BotaoESP.Text = ESPAtivo and "BOX: ON" or "BOX: OFF"
    BotaoESP.BackgroundColor3 = ESPAtivo
        and Color3.fromRGB(20,145,65)
        or Color3.fromRGB(150,35,35)
end)

-- BOTÃO TRACER
BotaoTracer.MouseButton1Click:Connect(function()
    TracerAtivo = not TracerAtivo

    BotaoTracer.Text = TracerAtivo and "TRACER: ON" or "TRACER: OFF"
    BotaoTracer.BackgroundColor3 = TracerAtivo
        and Color3.fromRGB(20,145,65)
        or Color3.fromRGB(150,35,35)
end)

-- JOGADORES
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

-- ATUALIZAÇÃO
RunService:BindToRenderStep(
    "FiveM2D_Atualizacao",
    Enum.RenderPriority.Camera.Value + 1,
    function()
        Camera = workspace.CurrentCamera

        for player, dados in pairs(Desenhos) do
            Atualizar(player,dados)
        end
    end
)



-- FOV
local Player = LocalPlayer
local Camera = workspace.CurrentCamera

local Enabled = false
local FOVSize = 150
local Target = nil

Secao("FOV", 4)
local Toggle = BotaoPainel("FOV: DESATIVADO", 5)
local SizeLabel = Instance.new("TextLabel")
SizeLabel.Size = UDim2.new(1, -4, 0, 24)
SizeLabel.BackgroundTransparency = 1
SizeLabel.TextColor3 = Color3.new(1,1,1)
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
    b.BackgroundColor3 = Color3.fromRGB(65,65,75)
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 11
    Instance.new("UICorner", b).CornerRadius = UDim.new(0,6)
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
    Toggle.BackgroundColor3 = Enabled and Color3.fromRGB(35,130,65) or Color3.fromRGB(130,35,35)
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

-- Encontrar cabeça dentro do FOV
RunService.RenderStepped:Connect(function()
    Camera = workspace.CurrentCamera

    local Center = Camera.ViewportSize / 2
    Circle.Position = UDim2.fromOffset(Center.X, Center.Y)

    if not Enabled then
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
                    local Distance =
                        (Vector2.new(Position.X, Position.Y) - Center).Magnitude

                    if Distance <= ClosestDistance then
                        ClosestDistance = Distance
                        ClosestTarget = Head
                    end
                end
            end
        end
    end

    Target = ClosestTarget

    -- A câmera acompanha o alvo selecionado
    if Target and Target.Parent then
        local CurrentCFrame = Camera.CFrame
        local Goal = CFrame.lookAt(
            CurrentCFrame.Position,
            Target.Position
        )

        Camera.CFrame = CurrentCFrame:Lerp(Goal, 0.18)
    end
end)


-- FREECAM
local UIS = UserInputService
local player = LocalPlayer
local camera = workspace.CurrentCamera

local ATIVADO = false
local PAINEL_FECHADO = false
local VELOCIDADE = 35
local VELOCIDADE_RAPIDA = 100
local SENSIBILIDADE = 0.0025
local VELOCIDADE_GIRO = math.rad(65)
local conexao
local yaw, pitch, roll = 0, 0, 0
local posicao
local transparencias = {}
local movimentoSalvo = nil

Secao("FREECAM", 8)
local painel = Menu
local titulo = Titulo
local fechar = fecharPainel
local botao = BotaoPainel("FREECAM: ATIVAR", 9)
local function atualizarBotao()
    if ATIVADO then
        botao.Text = "FREECAM: DESATIVAR"
        botao.BackgroundColor3 = Color3.fromRGB(65,65,70)
    else
        botao.Text = "FREECAM: ATIVAR"
        botao.BackgroundColor3 = Color3.fromRGB(155,25,35)
    end
end

-- Personagem
local function esconderPersonagem()
	local character = player.Character
	if not character then return end

	transparencias = {}

	for _, objeto in ipairs(character:GetDescendants()) do
		if objeto:IsA("BasePart") then
			transparencias[objeto] = {
				tipo = "parte",
				valor = objeto.LocalTransparencyModifier
			}
			objeto.LocalTransparencyModifier = 1
		end
	end
end

local function mostrarPersonagem()
	for objeto, dados in pairs(transparencias) do
		if objeto and objeto.Parent then
			if dados.tipo == "parte" then
				objeto.LocalTransparencyModifier = dados.valor
			end
		end
	end

	transparencias = {}
end

-- Movimento
local function pararPersonagem()
	local character = player.Character
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")

	if not humanoid then return end

	movimentoSalvo = {
		humanoid = humanoid,
		walkSpeed = humanoid.WalkSpeed,
		jumpPower = humanoid.JumpPower,
		jumpHeight = humanoid.JumpHeight,
		autoRotate = humanoid.AutoRotate
	}

	humanoid.WalkSpeed = 0
	humanoid.JumpPower = 0
	humanoid.JumpHeight = 0
	humanoid.AutoRotate = false

	local root = character:FindFirstChild("HumanoidRootPart")
	if root then
		root.AssemblyLinearVelocity = Vector3.zero
		root.AssemblyAngularVelocity = Vector3.zero
	end
end

local function restaurarMovimento()
	if not movimentoSalvo then return end

	local dados = movimentoSalvo
	movimentoSalvo = nil

	local humanoid = dados.humanoid
	if humanoid and humanoid.Parent then
		humanoid.WalkSpeed = dados.walkSpeed
		humanoid.JumpPower = dados.jumpPower
		humanoid.JumpHeight = dados.jumpHeight
		humanoid.AutoRotate = dados.autoRotate
	end
end

-- Câmera
local function restaurarCamera()
	camera = workspace.CurrentCamera
	if not camera then return end

	local character = player.Character
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")

	camera.CameraType = Enum.CameraType.Custom

	if humanoid then
		camera.CameraSubject = humanoid
	end

	UIS.MouseBehavior = Enum.MouseBehavior.Default
	UIS.MouseIconEnabled = true
end

end

local function desativar()
	ATIVADO = false

	if conexao then
		conexao:Disconnect()
		conexao = nil
	end

	mostrarPersonagem()
	restaurarMovimento()
	restaurarCamera()
	atualizarBotao()
end

local function ativar()
	if ATIVADO then return end

	camera = workspace.CurrentCamera
	if not camera then return end

	ATIVADO = true

	local cf = camera.CFrame
	posicao = cf.Position

	local look = cf.LookVector
	yaw = math.atan2(-look.X, -look.Z)
	pitch = math.asin(math.clamp(look.Y, -1, 1))
	roll = 0

	esconderPersonagem()
	pararPersonagem()

	UIS.MouseBehavior = Enum.MouseBehavior.LockCenter
	UIS.MouseIconEnabled = false

	camera.CameraType = Enum.CameraType.Scriptable
	atualizarBotao()

	conexao = RunService.RenderStepped:Connect(function(dt)
		if not ATIVADO then return end

		camera = workspace.CurrentCamera
		if not camera then return end

		local delta = UIS:GetMouseDelta()

		yaw = yaw - delta.X * SENSIBILIDADE
		pitch = math.clamp(
			pitch - delta.Y * SENSIBILIDADE,
			math.rad(-89),
			math.rad(89)
		)

		if UIS:IsKeyDown(Enum.KeyCode.Q) then
			roll = roll + VELOCIDADE_GIRO * dt
		end

		if UIS:IsKeyDown(Enum.KeyCode.E) then
			roll = roll - VELOCIDADE_GIRO * dt
		end

		local velocidade = VELOCIDADE
		if UIS:IsKeyDown(Enum.KeyCode.LeftShift)
			or UIS:IsKeyDown(Enum.KeyCode.RightShift) then
			velocidade = VELOCIDADE_RAPIDA
		end

		local frente = Vector3.new(
			-math.sin(yaw),
			0,
			-math.cos(yaw)
		)

		local direita = Vector3.new(
			math.cos(yaw),
			0,
			-math.sin(yaw)
		)

		local movimento = Vector3.zero

		if UIS:IsKeyDown(Enum.KeyCode.W) then
			movimento += frente
		end

		if UIS:IsKeyDown(Enum.KeyCode.S) then
			movimento -= frente
		end

		if UIS:IsKeyDown(Enum.KeyCode.D) then
			movimento += direita
		end

		if UIS:IsKeyDown(Enum.KeyCode.A) then
			movimento -= direita
		end

		if UIS:IsKeyDown(Enum.KeyCode.Space) then
			movimento += Vector3.yAxis
		end

		if UIS:IsKeyDown(Enum.KeyCode.LeftControl)
			or UIS:IsKeyDown(Enum.KeyCode.RightControl) then
			movimento -= Vector3.yAxis
		end

		if movimento.Magnitude > 0 then
			posicao += movimento.Unit * velocidade * dt
		end

		camera.CFrame =
			CFrame.new(posicao)
			* CFrame.Angles(0, yaw, 0)
			* CFrame.Angles(pitch, 0, 0)
			* CFrame.Angles(0, 0, roll)
	end)
end

local function alternar()
	if ATIVADO then
		desativar()
	else
		ativar()
	end
end

-- Botões
botao.MouseButton1Click:Connect(alternar)

fechar.MouseButton1Click:Connect(function()
    painel.Visible = false
end)

-- Atalho SHIFT + P
UIS.InputBegan:Connect(function(input, processado)
	if processado then return end

	if input.KeyCode == Enum.KeyCode.P
		and (UIS:IsKeyDown(Enum.KeyCode.LeftShift)
		or UIS:IsKeyDown(Enum.KeyCode.RightShift)) then
		alternar()
	end
end)

-- Se renascer, encerra a Freecam e restaura a câmera
player.CharacterAdded:Connect(function()
	if ATIVADO then
		desativar()
	else
		task.defer(restaurarCamera)
	end
end)

atualizarBotao()
