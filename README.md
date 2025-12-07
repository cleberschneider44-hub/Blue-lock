-- Variáveis
local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")
local kickRange = 30 -- Distância para chutar a bola
local goal = workspace.Goal.Position -- Posição do gol (ajuste conforme necessário)

-- Função para chutar a bola
local function chutarBola()
    local bola = workspace:FindFirstChild("Bola") -- Certifique-se de que a bola existe no workspace
    if bola and (bola.Position - humanoidRootPart.Position).magnitude <= kickRange then
        -- Define a direção do chute
        local direction = (goal - bola.Position).unit
        local forza = 1000 -- Força do chute (ajuste conforme necessário)

        -- Aplica uma força à bola
        local bodyVelocity = Instance.new("BodyVelocity")
        bodyVelocity.Velocity = direction * forza
        bodyVelocity.MaxForce = Vector3.new(5000, 5000, 5000)
        bodyVelocity.Parent = bola
        
        -- Remove o BodyVelocity após um tempo para não afetar outros movimentos
        game:GetService("Debris"):AddItem(bodyVelocity, 0.1)

        print(player.Name .. " chutou a bola em direção ao gol!")
    end
end

-- Função de verificação
local function verificarPosicao()
    while true do
        wait(1) -- Intervalo de verificação
        if humanoidRootPart.Position.Y < 0 then
            return -- Para o script se o jogador cair
        end
        
        chutarBola() -- Chuta a bola se estiver na posição correta
    end
end

-- Iniciar
verificarPosicao()
