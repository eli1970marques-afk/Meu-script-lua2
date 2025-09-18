--[[ 
    🌌 Astro Hub 🌌
    Inspiração: Cartola Hub
    by Kelvismatos2
]]

-- Serviços
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local StarterGui = game:GetService("StarterGui")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- Interface
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 320, 0, 380)
Frame.Position = UDim2.new(0.3, 0, 0.3, 0)
Frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
Frame.Active = true
Frame.Draggable = false -- começa travado
Frame.Visible = true

local UICorner = Instance.new("UICorner", Frame)
UICorner.CornerRadius = UDim.new(0, 12)

-- Fechar
local Close = Instance.new("TextButton", Frame)
Close.Size = UDim2.new(0, 30, 0, 30)
Close.Position = UDim2.new(1, -35, 0, 5)
Close.Text = "X"
Close.TextColor3 = Color3.fromRGB(255,0,0)
Close.BackgroundTransparency = 1
Close.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

-- Título
local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Text = "🌌 Astro Hub 🌌"
Title.TextColor3 = Color3.fromRGB(0, 200, 255)
Title.BackgroundTransparency = 1
Title.TextScaled = true

-- Subtítulo (by)
local SubTitle = Instance.new("TextLabel", Frame)
SubTitle.Size = UDim2.new(1, 0, 0, 20)
SubTitle.Position = UDim2.new(0, 0, 0, 40)
SubTitle.Text = "by Kelvismatos2"
SubTitle.TextColor3 = Color3.fromRGB(200,200,200)
SubTitle.BackgroundTransparency = 1
SubTitle.TextScaled = false

-- Link
local Link = Instance.new("TextLabel", Frame)
Link.Size = UDim2.new(1, -10, 0, 20)
Link.Position = UDim2.new(0, 5, 0, 65)
Link.Text = "👈 meu canal: youtube.com/@kelvismatos0"
Link.TextColor3 = Color3.fromRGB(0, 255, 0)
Link.BackgroundTransparency = 1
Link.TextScaled = false
Link.TextWrapped = true

-- Rodapé
local Rodape = Instance.new("TextLabel", Frame)
Rodape.Size = UDim2.new(1, 0, 0, 20)
Rodape.Position = UDim2.new(0, 0, 1, -20)
Rodape.Text = "inspiração: cartola hub"
Rodape.TextColor3 = Color3.fromRGB(120,120,120)
Rodape.BackgroundTransparency = 1
Rodape.TextScaled = false

-- Funções
local function SendMessage(msg)
    StarterGui:SetCore("ChatMakeSystemMessage", {
        Text = "[Astro Hub] "..msg,
        Color = Color3.fromRGB(0,255,255),
        Font = Enum.Font.SourceSansBold,
        FontSize = Enum.FontSize.Size24
    })
end

-- Toggle arrastar com L
local draggable = false
UIS.InputBegan:Connect(function(input, gameProcessed)
    if not gameProcessed and input.KeyCode == Enum.KeyCode.L then
        draggable = not draggable
        Frame.Draggable = draggable
        if draggable then
            SendMessage("Interface liberada para mover (pressione L novamente para travar)")
        else
            SendMessage("Interface travada (pressione L para mover)")
        end
    end
end)

-- Comandos
local Commands = {}

-- Velocidade
Commands["speed"] = function()
    LocalPlayer.Character.Humanoid.WalkSpeed = 100
    SendMessage("Velocidade aumentada!")
end

-- Pulo
Commands["jump"] = function()
    LocalPlayer.Character.Humanoid.JumpPower = 200
    SendMessage("Pulo aumentado!")
end

-- Spin
Commands["spin"] = function()
    spawn(function()
        while wait() do
            if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                LocalPlayer.Character.HumanoidRootPart.CFrame = LocalPlayer.Character.HumanoidRootPart.CFrame * CFrame.Angles(0, math.rad(20), 0)
            end
        end
    end)
    SendMessage("Spin ativado!")
end

-- Ficar gigante
Commands["giant"] = function()
    for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
        if part:IsA("BasePart") then
            part.Size = part.Size * 3
        end
    end
    SendMessage("Você ficou gigante!")
end

-- Banir jogador
Commands["ban"] = function(name)
    local plr = Players:FindFirstChild(name)
    if plr then
        plr:Kick("Banido pelo Astro Hub!")
        SendMessage("Jogador banido: "..name)
    end
end

-- Expulsar (pode voltar)
Commands["kick"] = function(name)
    local plr = Players:FindFirstChild(name)
    if plr and plr.Character then
        plr.Character:Destroy()
        SendMessage("Jogador expulso: "..name)
    end
end

-- Teleportar até você
Commands["bring"] = function(name)
    local plr = Players:FindFirstChild(name)
    if plr and plr.Character and LocalPlayer.Character then
        plr.Character:MoveTo(LocalPlayer.Character.HumanoidRootPart.Position)
        SendMessage("Jogador trazido até você: "..name)
    end
end

-- Congelar 100s
Commands["freeze"] = function(name)
    local plr = Players:FindFirstChild(name)
    if plr and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = plr.Character.HumanoidRootPart
        hrp.Anchored = true
        SendMessage("Jogador congelado: "..name)
        delay(100, function()
            hrp.Anchored = false
        end)
    end
end

-- Prender em bloco 100s
Commands["jail"] = function(name)
    local plr = Players:FindFirstChild(name)
    if plr and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
        local part = Instance.new("Part", workspace)
        part.Size = Vector3.new(6,6,6)
        part.Position = plr.Character.HumanoidRootPart.Position
        part.Anchored = true
        part.Transparency = 0.5
        part.CanCollide = true
        SendMessage("Jogador preso: "..name)
        delay(100, function()
            part:Destroy()
        end)
    end
end

-- Spawnar Brainrot (ignora maiúsculas/minúsculas)
Commands["spawn"] = function(name)
    local lowerName = string.lower(name)
    local found = nil
    for _, item in pairs(ReplicatedStorage:GetChildren()) do
        if string.lower(item.Name) == lowerName then
            found = item
            break
        end
    end
    if found then
        local clone = found:Clone()
        clone.Parent = workspace
        if workspace:FindFirstChild("Esteira") then
            clone:MoveTo(workspace.Esteira.Position + Vector3.new(0,3,0))
        end
        SendMessage("Brainrot spawnado: "..found.Name)
    else
        SendMessage("Brainrot não encontrado: "..name)
    end
end

-- Lista de comandos
Commands["cmds"] = function()
    SendMessage("Comandos disponíveis:")
    SendMessage(";speed | ;jump | ;spin | ;giant")
    SendMessage(";ban nome | ;kick nome | ;bring nome")
    SendMessage(";freeze nome | ;jail nome")
    SendMessage(";spawn NomeDoBrainrot")
end

-- Chat Listener
LocalPlayer.Chatted:Connect(function(msg)
    if string.sub(msg,1,1) == ";" then
        local args = string.split(string.sub(msg,2), " ")
        local cmd = string.lower(args[1])
        table.remove(args,1)
        if Commands[cmd] then
            Commands[cmd](unpack(args))
        else
            SendMessage("Comando não encontrado: "..cmd)
        end
    end
end)

SendMessage("Astro Hub carregado com sucesso!")
SendMessage("Digite ;cmds para ver todos os comandos")
SendMessage("Pressione L para ativar/desativar movimentação da interface")
