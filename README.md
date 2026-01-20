local ReplicatedStorage = game:GetService("ReplicatedStorage")
local PlayerGui = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")

-- 既存のGUIがあれば削除
if PlayerGui:FindFirstChild("SimpleAnnounce") then
    PlayerGui.SimpleAnnounce:Destroy()
end

-- GUI作成
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SimpleAnnounce"
ScreenGui.Parent = PlayerGui

-- メイン枠
local Frame = Instance.new("Frame")
Frame.Size = UDim2.new(0, 300, 0, 120)
Frame.Position = UDim2.new(0.5, -150, 0.4, 0)
Frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Frame.BorderSizePixel = 2
Frame.Active = true
Frame.Draggable = true
Frame.Parent = ScreenGui

-- タイトル
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "Global Announcement"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
Title.Parent = Frame

-- メッセージ入力欄 (高さを調整してスッキリさせました)
local Input = Instance.new("TextBox")
Input.Size = UDim2.new(1, -20, 0, 35)
Input.Position = UDim2.new(0, 10, 0, 40)
Input.PlaceholderText = "アナウンス内容を入力..."
Input.Text = ""
Input.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
Input.TextColor3 = Color3.new(0, 0, 0)
Input.Parent = Frame

-- 送信ボタン
local SendBtn = Instance.new("TextButton")
SendBtn.Size = UDim2.new(1, -20, 0, 30)
SendBtn.Position = UDim2.new(0, 10, 0, 80)
SendBtn.Text = "サーバー全員に送信"
SendBtn.BackgroundColor3 = Color3.fromRGB(0, 120, 0)
SendBtn.TextColor3 = Color3.new(1, 1, 1)
SendBtn.Parent = Frame

-- サーバー送信処理
local AdminEvent = ReplicatedStorage:WaitForChild("AdminActionEvent")

SendBtn.MouseButton1Click:Connect(function()
    if Input.Text ~= "" then
        AdminEvent:FireServer("GlobalAnnouncement", Input.Text)
        SendBtn.Text = "送信完了！"
        wait(1)
        SendBtn.Text = "サーバー全員に送信"
    end
end)

-- 閉じるボタン (右上の小さな X)
local Close = Instance.new("TextButton")
Close.Size = UDim2.new(0, 20, 0, 20)
Close.Position = UDim2.new(1, -25, 0, 5)
Close.Text = "X"
Close.BackgroundColor3 = Color3.new(0.8, 0, 0)
Close.TextColor3 = Color3.new(1, 1, 1)
Close.Parent = Frame
Close.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)
