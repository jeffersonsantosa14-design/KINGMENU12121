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
local GUI = Instance.new("ScreenGui")
GUI.Name = "FiveM2D_Menu"
GUI.IgnoreGuiInset = true
GUI.ResetOnSpawn = false
GUI.Parent = LocalPlayer:WaitForChild("PlayerGui")

-- MENU
local Menu = Instance.new("Frame")
Menu.Size = UDim2.fromOffset(200, 145)
Menu.Position = UDim2.new(0, 25, 0.35, 0)
Menu.BackgroundColor3 = Color3.fromRGB(18, 18, 23)
Menu.BorderSizePixel = 0
Menu.Active = true
Menu.Draggable = true
Menu.Parent = GUI

Instance.new("UICorner", Menu).CornerRadius = UDim.new(0, 10)

local Titulo = Instance.new("TextLabel")
Titulo.Size = UDim2.new(1, 0, 0, 35)
Titulo.BackgroundTransparency = 1
Titulo.Text = "FIVEM 2D"
Titulo.TextColor3 = Color3.new(1,1,1)
Titulo.Font = Enum.Font.GothamBold
Titulo.TextSize = 17
Titulo.Parent = Menu

local function CriarBotao(texto, posicao)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0.88, 0, 0, 37)
    b.Position = UDim2.new(0.06, 0, 0, posicao)
    b.BackgroundColor3 = Color3.fromRGB(150, 35, 35)
    b.Text = texto
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 14
    b.Parent = Menu

    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 7)
    return b
end

local BotaoESP = CriarBotao("BOX: OFF", 40)
local BotaoTracer = CriarBotao("TRACER: OFF", 88)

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


-- MINI FOV PANEL - ROBLOX STUDIO
-- Coloque em StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local Player = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local Enabled = false
local FOVSize = 150
local Target = nil

-- GUI
local Gui = Instance.new("ScreenGui")
Gui.Name = "MiniFOV"
Gui.ResetOnSpawn = false
Gui.Parent = Player:WaitForChild("PlayerGui")

-- Painel
local Panel = Instance.new("Frame")
Panel.Size = UDim2.new(0, 220, 0, 170)
Panel.Position = UDim2.new(0, 30, 0.4, 0)
Panel.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
Panel.BorderSizePixel = 0
Panel.Parent = Gui

Instance.new("UICorner", Panel).CornerRadius = UDim.new(0, 10)

local Stroke = Instance.new("UIStroke")
Stroke.Color = Color3.fromRGB(180, 40, 255)
Stroke.Thickness = 2
Stroke.Parent = Panel

-- Título
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 35)
Title.BackgroundTransparency = 1
Title.Text = "MINI FOV"
Title.TextColor3 = Color3.fromRGB(200, 100, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 17
Title.Parent = Panel

-- Botão ativar
local Toggle = Instance.new("TextButton")
Toggle.Size = UDim2.new(0, 180, 0, 32)
Toggle.Position = UDim2.new(0, 20, 0, 45)
Toggle.BackgroundColor3 = Color3.fromRGB(130, 35, 35)
Toggle.Text = "FOV: DESATIVADO"
Toggle.TextColor3 = Color3.new(1,1,1)
Toggle.Font = Enum.Font.GothamBold
Toggle.TextSize = 12
Toggle.Parent = Panel

Instance.new("UICorner", Toggle).CornerRadius = UDim.new(0, 6)

-- Tamanho
local SizeLabel = Instance.new("TextLabel")
SizeLabel.Size = UDim2.new(1, 0, 0, 25)
SizeLabel.Position = UDim2.new(0, 0, 0, 83)
SizeLabel.BackgroundTransparency = 1
SizeLabel.TextColor3 = Color3.new(1,1,1)
SizeLabel.Font = Enum.Font.Gotham
SizeLabel.TextSize = 13
SizeLabel.Parent = Panel

-- Diminuir
local Minus = Instance.new("TextButton")
Minus.Size = UDim2.new(0, 45, 0, 30)
Minus.Position = UDim2.new(0, 20, 0, 120)
Minus.Text = "-"
Minus.Parent = Panel

-- Aumentar
local Plus = Instance.new("TextButton")
Plus.Size = UDim2.new(0, 45, 0, 30)
Plus.Position = UDim2.new(1, -65, 0, 120)
Plus.Text = "+"
Plus.Parent = Panel

-- Círculo FOV
local Circle = Instance.new("Frame")
Circle.Name = "FOVCircle"
Circle.AnchorPoint = Vector2.new(0.5, 0.5)
Circle.Position = UDim2.fromScale(0.5, 0.5)
Circle.Size = UDim2.fromOffset(FOVSize * 2, FOVSize * 2)
Circle.BackgroundTransparency = 1
Circle.Visible = false
Circle.Parent = Gui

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

-- Arrastar painel
local Dragging = false
local DragStart
local StartPosition

Title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        Dragging = true
        DragStart = input.Position
        StartPosition = Panel.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if Dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local Delta = input.Position - DragStart
        Panel.Position = UDim2.new(
            StartPosition.X.Scale,
            StartPosition.X.Offset + Delta.X,
            StartPosition.Y.Scale,
            StartPosition.Y.Offset + Delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        Dragging = false
    end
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

-- FREECAM VISUAL
-- SHIFT + P: ativar/desativar
-- WASD: movimentar
-- SPACE: subir | CTRL: descer
-- SHIFT: acelerar
-- Q / E: girar lentamente para os lados
-- X: esconder somente o painel

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

local ATIVADO = false
local PAINEL_FECHADO = false

local VELOCIDADE = 35
local VELOCIDADE_RAPIDA = 100
local SENSIBILIDADE = 0.0025
local VELOCIDADE_GIRO = math.rad(65)

local conexao
local yaw = 0
local pitch = 0
local roll = 0
local posicao

local transparencias = {}
local movimentoSalvo = nil

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "FreecamVisual"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local painel = Instance.new("Frame")
painel.Name = "Painel"
painel.Size = UDim2.fromOffset(210, 100)
painel.Position = UDim2.new(0, 20, 0.5, -50)
painel.BackgroundColor3 = Color3.fromRGB(13, 13, 16)
painel.BorderSizePixel = 0
painel.Parent = gui

local canto = Instance.new("UICorner")
canto.CornerRadius = UDim.new(0, 9)
canto.Parent = painel

local borda = Instance.new("UIStroke")
borda.Color = Color3.fromRGB(210, 25, 35)
borda.Thickness = 1.5
borda.Parent = painel

local titulo = Instance.new("TextLabel")
titulo.Size = UDim2.new(1, -35, 0, 35)
titulo.Position = UDim2.fromOffset(10, 3)
titulo.BackgroundTransparency = 1
titulo.Text = "FREECAM VISUAL"
titulo.TextColor3 = Color3.fromRGB(255, 255, 255)
titulo.Font = Enum.Font.GothamBold
titulo.TextSize = 14
titulo.TextXAlignment = Enum.TextXAlignment.Left
titulo.Parent = painel

local fechar = Instance.new("TextButton")
fechar.Size = UDim2.fromOffset(25, 25)
fechar.Position = UDim2.new(1, -30, 0, 5)
fechar.BackgroundColor3 = Color3.fromRGB(130, 20, 30)
fechar.Text = "X"
fechar.TextColor3 = Color3.new(1, 1, 1)
fechar.Font = Enum.Font.GothamBold
fechar.TextSize = 13
fechar.Parent = painel

local fecharCanto = Instance.new("UICorner")
fecharCanto.CornerRadius = UDim.new(0, 5)
fecharCanto.Parent = fechar

local botao = Instance.new("TextButton")
botao.Size = UDim2.new(1, -20, 0, 38)
botao.Position = UDim2.fromOffset(10, 52)
botao.BackgroundColor3 = Color3.fromRGB(155, 25, 35)
botao.Text = "ATIVAR"
botao.TextColor3 = Color3.new(1, 1, 1)
botao.Font = Enum.Font.GothamBold
botao.TextSize = 14
botao.Parent = painel

local botaoCanto = Instance.new("UICorner")
botaoCanto.CornerRadius = UDim.new(0, 6)
botaoCanto.Parent = botao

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

local function atualizarBotao()
	if ATIVADO then
		botao.Text = "DESATIVAR"
		botao.BackgroundColor3 = Color3.fromRGB(65, 65, 70)
	else
		botao.Text = "ATIVAR"
		botao.BackgroundColor3 = Color3.fromRGB(155, 25, 35)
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
	PAINEL_FECHADO = true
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
