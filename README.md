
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
