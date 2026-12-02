-- ==========================================
-- FREECAM INTEGRADA AO PAINEL
-- ==========================================

local FreecamAtiva = false
local FreecamConexao = nil

local FreecamPosicao
local FreecamYaw = 0
local FreecamPitch = 0
local FreecamRoll = 0

local FreecamVelocidade = 35
local FreecamVelocidadeRapida = 100
local FreecamSensibilidade = 0.0025
local FreecamGiro = math.rad(65)

local FreecamTransparencias = {}
local FreecamMovimentoSalvo = nil

local FreecamCameraAnterior = nil

Secao("FREECAM", 8)

local BotaoFreecam = BotaoPainel(
    "FREECAM: DESATIVADA",
    9
)

local function AtualizarBotaoFreecam()
    if FreecamAtiva then
        BotaoFreecam.Text = "FREECAM: ATIVADA"
        BotaoFreecam.BackgroundColor3 =
            Color3.fromRGB(20, 145, 65)
    else
        BotaoFreecam.Text = "FREECAM: DESATIVADA"
        BotaoFreecam.BackgroundColor3 =
            Color3.fromRGB(150, 35, 35)
    end
end

local function FreecamEsconderPersonagem()
    local personagem = LocalPlayer.Character
    if not personagem then return end

    FreecamTransparencias = {}

    for _, objeto in ipairs(personagem:GetDescendants()) do
        if objeto:IsA("BasePart") then
            FreecamTransparencias[objeto] =
                objeto.LocalTransparencyModifier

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
    local humanoid = personagem and
        personagem:FindFirstChildOfClass("Humanoid")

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
    local humanoid = personagem and
        personagem:FindFirstChildOfClass("Humanoid")

    if humanoid then
        camera.CameraSubject = humanoid
    end

    UserInputService.MouseBehavior =
        Enum.MouseBehavior.Default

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

    FreecamCameraAnterior = camera.CFrame

    FreecamAtiva = true

    local cf = camera.CFrame
    FreecamPosicao = cf.Position

    local look = cf.LookVector

    FreecamYaw = math.atan2(-look.X, -look.Z)
    FreecamPitch = math.asin(
        math.clamp(look.Y, -1, 1)
    )

    FreecamRoll = 0

    FreecamEsconderPersonagem()
    FreecamPararPersonagem()

    camera.CameraType = Enum.CameraType.Scriptable

    UserInputService.MouseBehavior =
        Enum.MouseBehavior.LockCenter

    UserInputService.MouseIconEnabled = false

    AtualizarBotaoFreecam()

    FreecamConexao = RunService.RenderStepped:Connect(function(dt)
        if not FreecamAtiva then return end

        camera = workspace.CurrentCamera
        if not camera then return end

        local delta = UserInputService:GetMouseDelta()

        FreecamYaw =
            FreecamYaw - delta.X * FreecamSensibilidade

        FreecamPitch = math.clamp(
            FreecamPitch - delta.Y * FreecamSensibilidade,
            math.rad(-89),
            math.rad(89)
        )

        -- GIRAR DEVAGAR
        if UserInputService:IsKeyDown(Enum.KeyCode.Q) then
            FreecamRoll =
                FreecamRoll + FreecamGiro * dt
        end

        if UserInputService:IsKeyDown(Enum.KeyCode.E) then
            FreecamRoll =
                FreecamRoll - FreecamGiro * dt
        end

        -- VELOCIDADE
        local velocidade = FreecamVelocidade

        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift)
        or UserInputService:IsKeyDown(Enum.KeyCode.RightShift) then
            velocidade = FreecamVelocidadeRapida
        end

        -- DIREÇÕES
        local frente = Vector3.new(
            -math.sin(FreecamYaw),
            0,
            -math.cos(FreecamYaw)
        )

        local direita = Vector3.new(
            math.cos(FreecamYaw),
            0,
            -math.sin(FreecamYaw)
        )

        local movimento = Vector3.zero

        if UserInputService:IsKeyDown(Enum.KeyCode.W) then
            movimento += frente
        end

        if UserInputService:IsKeyDown(Enum.KeyCode.S) then
            movimento -= frente
        end

        if UserInputService:IsKeyDown(Enum.KeyCode.D) then
            movimento += direita
        end

        if UserInputService:IsKeyDown(Enum.KeyCode.A) then
            movimento -= direita
        end

        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
            movimento += Vector3.yAxis
        end

        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl)
        or UserInputService:IsKeyDown(Enum.KeyCode.RightControl) then
            movimento -= Vector3.yAxis
        end

        if movimento.Magnitude > 0 then
            FreecamPosicao +=
                movimento.Unit * velocidade * dt
        end

        camera.CFrame =
            CFrame.new(FreecamPosicao)
            * CFrame.Angles(0, FreecamYaw, 0)
            * CFrame.Angles(FreecamPitch, 0, 0)
            * CFrame.Angles(0, 0, FreecamRoll)
    end)
end

local function AlternarFreecam()
    if FreecamAtiva then
        DesativarFreecam()
    else
        AtivarFreecam()
    end
end

BotaoFreecam.MouseButton1Click:Connect(AlternarFreecam)

-- SHIFT + P
UserInputService.InputBegan:Connect(function(input, processado)
    if processado then return end

    if input.KeyCode == Enum.KeyCode.P then
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift)
        or UserInputService:IsKeyDown(Enum.KeyCode.RightShift) then
            AlternarFreecam()
        end
    end
end)

LocalPlayer.CharacterAdded:Connect(function()
    if FreecamAtiva then
        DesativarFreecam()
    end
end)

AtualizarBotaoFreecam()
