local KhalUI = loadstring(game:HttpGet("URL_KHAL_UI"))()

-- Buat Window Baru
local Window = KhalUI.new("Nama Script Kamu", "Dark", UDim2.new(0, 600, 0, 400))

-- Buat Tab
local MainTab = Window:CreateTab("Main", "🏠")
local SettingsTab = Window:CreateTab("Settings", "⚙️")
local PlayerTab = Window:CreateTab("Player", "👤")

-- Tambah Elements ke Tab
Window:AddButton(MainTab, "Click Me!", function()
    print("Button clicked!")
    Window:Notify("Success", "Button clicked!", "Success")
end)

Window:AddToggle(MainTab, "Auto Farm", false, function(enabled)
    print("Auto Farm:", enabled)
end)

Window:AddSlider(MainTab, "Walk Speed", 16, 500, 16, function(value)
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = value
end)

Window:AddDropdown(MainTab, "Select Weapon", {"Sword", "Gun", "Magic"}, function(selected)
    print("Selected:", selected)
end)

Window:AddTextbox(MainTab, "Player Name", "Enter name...", function(text)
    print("Entered:", text)
end)

Window:AddKeybind(SettingsTab, "Toggle UI", Enum.KeyCode.RightControl, function(key)
    print("New keybind:", key)
end)

Window:AddColorPicker(SettingsTab, "Theme Color", Color3.fromRGB(124, 77, 255), function(color)
    print("Color changed:", color)
end)

Window:AddLabel(MainTab, "Features", true) -- Header
Window:AddLabel(MainTab, "This is a description") -- Normal text

