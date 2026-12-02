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
