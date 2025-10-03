-- Infinite Yield FE - Script Básico
-- ATENÇÃO: Para uso educacional apenas

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()

-- Interface principal
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local ScrollingFrame = Instance.new("ScrollingFrame")
local UIListLayout = Instance.new("UIListLayout")
local OpenButton = Instance.new("TextButton")

ScreenGui.Parent = game.CoreGui
ScreenGui.Name = "InfiniteYield"

-- Botão para abrir/fechar
OpenButton.Parent = ScreenGui
OpenButton.Size = UDim2.new(0, 100, 0, 30)
OpenButton.Position = UDim2.new(0, 10, 0, 10)
OpenButton.Text = "Abrir IY"
OpenButton.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
OpenButton.TextColor3 = Color3.fromRGB(255, 255, 255)

-- Frame principal
MainFrame.Parent = ScreenGui
MainFrame.Size = UDim2.new(0, 300, 0, 400)
MainFrame.Position = UDim2.new(0, 10, 0, 50)
MainFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
MainFrame.Visible = false

-- Área de rolagem para comandos
ScrollingFrame.Parent = MainFrame
ScrollingFrame.Size = UDim2.new(1, 0, 1, 0)
ScrollingFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
ScrollingFrame.ScrollBarThickness = 5

UIListLayout.Parent = ScrollingFrame
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder

-- Função para criar botões de comando
local function createCommandButton(name, description, func)
    local button = Instance.new("TextButton")
    local descLabel = Instance.new("TextLabel")
    
    button.Parent = ScrollingFrame
    button.Size = UDim2.new(1, -10, 0, 30)
    button.Position = UDim2.new(0, 5, 0, 0)
    button.Text = name
    button.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    
    descLabel.Parent = button
    descLabel.Size = UDim2.new(1, 0, 0, 15)
    descLabel.Position = UDim2.new(0, 0, 1, 0)
    descLabel.Text = description
    descLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    descLabel.TextSize = 10
    descLabel.BackgroundTransparency = 1
    
    button.MouseButton1Click:Connect(func)
end

-- Comandos básicos
local commands = {
    {
        name = "Fly",
        description = "Ativa/Desativa voo",
        func = function()
            loadstring(game:HttpGet("https://raw.githubusercontent.com/XNEOFF/FlyGuiV3/main/FlyGuiV3.txt"))()
        end
    },
    {
        name = "Noclip",
        description = "Ativa noclip",
        func = function()
            local noclip = false
            local player = game.Players.LocalPlayer
            local character = player.Character or player.CharacterAdded:Wait()
            
            game:GetService("RunService").Stepped:Connect(function()
                if noclip and character and character:FindFirstChild("Humanoid") then
                    for _, part in pairs(character:GetDescendants()) do
                        if part:IsA("BasePart") then
                            part.CanCollide = false
                        end
                    end
                end
            end)
            
            noclip = not noclip
            print("Noclip: " .. tostring(noclip))
        end
    },
    {
        name = "God Mode",
        description = "Modo deus (alguns jogos)",
        func = function()
            local player = game.Players.LocalPlayer
            local character = player.Character or player.CharacterAdded:Wait()
            
            if character:FindFirstChild("Humanoid") then
                character.Humanoid.MaxHealth = math.huge
                character.Humanoid.Health = math.huge
            end
        end
    },
    {
        name = "Speed x2",
        description = "Aumenta velocidade",
        func = function()
            local player = game.Players.LocalPlayer
            local character = player.Character or player.CharacterAdded:Wait()
            
            if character:FindFirstChild("Humanoid") then
                character.Humanoid.WalkSpeed = 32
            end
        end
    },
    {
        name = "Jump x2",
        description = "Aumenta pulo",
        func = function()
            local player = game.Players.LocalPlayer
            local character = player.Character or player.CharacterAdded:Wait()
            
            if character:FindFirstChild("Humanoid") then
                character.Humanoid.JumpPower = 100
            end
        end
    },
    {
        name = "TP para Spawn",
        description = "Teleport para spawn",
        func = function()
            local player = game.Players.LocalPlayer
            local character = player.Character or player.CharacterAdded:Wait()
            
            local spawn = game:GetService("Workspace").SpawnLocation
            if spawn then
                character:SetPrimaryPartCFrame(spawn.CFrame)
            end
        end
    },
    {
        name = "Limpar Chat",
        description = "Limpa o chat local",
        func = function()
            local chat = game:GetService("CoreGui"):FindFirstChild("Chat")
            if chat then
                chat:ClearAllChildren()
            end
        end
    }
}

-- Criar botões para cada comando
for i, command in ipairs(commands) do
    createCommandButton(command.name, command.description, command.func)
end

-- Atualizar tamanho do canvas
UIListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    ScrollingFrame.CanvasSize = UDim2.new(0, 0, 0, UIListLayout.AbsoluteContentSize.Y)
end)

-- Toggle da interface
OpenButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
    OpenButton.Text = MainFrame.Visible and "Fechar IY" or "Abrir IY"
end)

-- Sistema de comandos por chat
LocalPlayer.Chatted:Connect(function(message)
    if message:sub(1, 1) == ";" then
        local command = message:sub(2):lower()
        
        if command == "fly" then
            loadstring(game:HttpGet("https://raw.githubusercontent.com/XNEOFF/FlyGuiV3/main/FlyGuiV3.txt"))()
        elseif command == "noclip" then
            -- Implementar noclip
        elseif command == "god" then
            -- Implementar god mode
        end
    end
end)

print("Infinite Yield carregado! Use ;comando no chat ou clique nos botões.")
