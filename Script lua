local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local GameSettings = UserSettings():GetService("UserGameSettings")

local env = (getgenv and getgenv()) or _G
if env.__ASLJ_CLEANUP then pcall(env.__ASLJ_CLEANUP) end

local CFG = {
    LOCK_PATH = {"Interface", "Game", "MouseLock"},
    JUMP_PATH = {"TouchGui", "TouchControlFrame", "JumpButton"},
    DEBOUNCE = 0.25,
    SETTLE = 0.15,
    TAKEOFF_TIMEOUT = 0.6,
    MAX_AIR = 3,
    PROBE = false,
    DOT_SIZE = 6,
    DOT_X = 0.5,
    DOT_Y = 0.353,
}

local player = Players.LocalPlayer
local gui = player:WaitForChild("PlayerGui")
local NAME = "ASLJ_Align"
local alive, armed, armedAt, leftGround, lastFire = true, false, 0, false, 0
local enabled = true
local dotEnabled = true
local faceDir = nil
local conns, hookedBtn, ui = {}, nil, nil

local function waitPath(root, path, t)
    local o = root
    for _, n in ipairs(path) do
        o = o and o:WaitForChild(n, t)
        if not o then return nil end
    end
    return o
end

local function lockButton()
    local o = waitPath(gui, CFG.LOCK_PATH, 1)
    if not o then return nil end
    if o:IsA("GuiButton") then return o end
    return o:FindFirstChildWhichIsA("GuiButton", true)
end

local function lockedNow()
    return UIS.MouseBehavior == Enum.MouseBehavior.LockCenter
        or GameSettings.RotationType == Enum.RotationType.CameraRelative
end

local function fire(sig)
    if getconnections then
        local ok, list = pcall(getconnections, sig)
        if ok and list and #list > 0 then
            for _, c in ipairs(list) do pcall(function() c:Fire() end) end
            return true
        end
    end
    if firesignal then return (pcall(firesignal, sig)) end
    return false
end

local function pressLock(btn)
    for _, s in ipairs({"Activated", "MouseButton1Click", "MouseButton1Down"}) do
        if fire(btn[s]) then return s end
    end
end

local function cameraDir()
    local look = workspace.CurrentCamera.CFrame.LookVector
    local flat = Vector3.new(look.X, 0, look.Z)
    if flat.Magnitude < 1e-3 then return nil end
    return flat.Unit
end

local function face(root, d)
    local p = root.Position
    root.CFrame = CFrame.lookAt(p, p + d)
    root.AssemblyAngularVelocity = Vector3.zero
end

local function parts()
    local c = player.Character
    local h = c and c:FindFirstChildOfClass("Humanoid")
    local r = c and c:FindFirstChild("HumanoidRootPart")
    if h and r and h.Health > 0 then return h, r end
end

local function onJumpPress()
    if not enabled then return end
    local hum, root = parts()
    if not hum or hum.FloorMaterial == Enum.Material.Air then return end
    local now = os.clock()
    if now - lastFire < CFG.DEBOUNCE then return end
    lastFire = now
    if not lockedNow() then
        local btn = lockButton()
        if btn then
            if not pressLock(btn) then warn("[ASLJ] sem getconnections/firesignal utilizavel") end
        else
            warn("[ASLJ] botao MouseLock nao encontrado")
        end
    end
    armed, armedAt, leftGround = true, now, false
    faceDir = cameraDir() or faceDir
    if faceDir then face(root, faceDir) end
end

local function holdFacing()
    if not armed then return end
    local hum, root = parts()
    if not hum then armed = false return end
    local now = os.clock()
    if now - armedAt > CFG.MAX_AIR then armed = false return end
    local air = hum.FloorMaterial == Enum.Material.Air

    if not leftGround then
        if air then
            leftGround = true
        else
            if now - armedAt > CFG.TAKEOFF_TIMEOUT then armed = false return end
            if lockedNow() or now - armedAt < CFG.SETTLE then
                faceDir = cameraDir() or faceDir
            end
        end
    elseif not air then
        armed = false
        return
    end

    if faceDir and (leftGround or lockedNow() or now - armedAt < CFG.SETTLE) then
        face(root, faceDir)
    end
end

RunService:BindToRenderStep(NAME, Enum.RenderPriority.Last.Value, holdFacing)
table.insert(conns, RunService.Stepped:Connect(holdFacing))
table.insert(conns, UIS.JumpRequest:Connect(onJumpPress))

task.spawn(function()
    while alive do
        local b = waitPath(gui, CFG.JUMP_PATH, 0)
        if b and b ~= hookedBtn then
            hookedBtn = b
            table.insert(conns, b.InputBegan:Connect(function(i)
                if i.UserInputType == Enum.UserInputType.Touch
                    or i.UserInputType == Enum.UserInputType.MouseButton1 then
                    onJumpPress()
                end
            end))
        end
        task.wait(1)
    end
end)

if CFG.PROBE then
    task.spawn(function()
        local last
        while alive do
            local b, h = lockButton(), select(1, parts())
            local s = string.format("MB=%s RT=%s AR=%s img=%s col=%s",
                tostring(UIS.MouseBehavior), tostring(GameSettings.RotationType),
                tostring(h and h.AutoRotate),
                tostring(b and b:IsA("ImageButton") and b.Image),
                tostring(b and b:IsA("ImageButton") and b.ImageColor3))
            if s ~= last then print("[ASLJ probe]", s) last = s end
            task.wait(0.1)
        end
    end)
end

local COL = {
    bg = Color3.fromRGB(20, 16, 32), bar = Color3.fromRGB(34, 26, 56),
    acc = Color3.fromRGB(139, 92, 246), on = Color3.fromRGB(34, 160, 90),
    off = Color3.fromRGB(190, 60, 60), txt = Color3.fromRGB(235, 230, 250),
    dim = Color3.fromRGB(135, 125, 160),
}

local function make(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props) do o[k] = v end
    o.Parent = parent
    return o
end

local function round(o, r)
    make("UICorner", {CornerRadius = UDim.new(0, r)}, o)
end

local function clampPos(target, x, y)
    local vp = workspace.CurrentCamera.ViewportSize
    local s = target.AbsoluteSize
    return UDim2.fromOffset(
        math.clamp(x, 0, math.max(0, vp.X - s.X)),
        math.clamp(y, 0, math.max(0, vp.Y - s.Y)))
end

local function makeDraggable(handle, target)
    local st = {moved = false}
    local dragging, dragInput, startPos, origin = false, nil, nil, nil
    table.insert(conns, handle.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.Touch
            or i.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging, dragInput, st.moved = true, i, false
            startPos, origin = i.Position, target.AbsolutePosition
            i.Changed:Connect(function()
                if i.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end))
    table.insert(conns, UIS.InputChanged:Connect(function(i)
        if not dragging then return end
        if i == dragInput or i.UserInputType == Enum.UserInputType.MouseMovement then
            local d = i.Position - startPos
            if d.Magnitude > 6 then st.moved = true end
            if st.moved then
                target.Position = clampPos(target, origin.X + d.X, origin.Y + d.Y)
            end
        end
    end))
    return st
end

ui = make("ScreenGui", {
    Name = "ASLJ_UI", ResetOnSpawn = false, IgnoreGuiInset = true,
    DisplayOrder = 999, ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
})

do
    local ok = pcall(function() ui.Parent = (gethui and gethui()) or game:GetService("CoreGui") end)
    if not ok or not ui.Parent then ui.Parent = gui end
end

local dot = make("Frame", {
    Name = "ScreenDot",
    Size = UDim2.fromOffset(CFG.DOT_SIZE, CFG.DOT_SIZE),
    Position = UDim2.fromScale(CFG.DOT_X, CFG.DOT_Y),
    AnchorPoint = Vector2.new(0.5, 0.5),
    BackgroundColor3 = Color3.new(0, 0, 0),
    BorderSizePixel = 0,
    Active = false,
    Visible = dotEnabled,
    ZIndex = 1,
}, ui)

round(dot, CFG.DOT_SIZE)

local main = make("Frame", {
    Size = UDim2.fromOffset(176, 108), Position = UDim2.fromOffset(24, 90),
    BackgroundColor3 = COL.bg, BorderSizePixel = 0,
}, ui)

round(main, 8)
make("UIStroke", {Color = COL.acc, Thickness = 1, Transparency = 0.45}, main)

local bar = make("Frame", {
    Size = UDim2.new(1, 0, 0, 24), BackgroundColor3 = COL.bar, BorderSizePixel = 0,
}, main)

round(bar, 8)

make("Frame", {
    Size = UDim2.new(1, 0, 0, 8), Position = UDim2.new(0, 0, 1, -8),
    BackgroundColor3 = COL.bar, BorderSizePixel = 0,
}, bar)

make("TextLabel", {
    Size = UDim2.new(1, -34, 1, 0), Position = UDim2.fromOffset(8, 0),
    BackgroundTransparency = 1, Text = "Auto ShiftLock", TextXAlignment = Enum.TextXAlignment.Left,
    Font = Enum.Font.GothamBold, TextSize = 12, TextColor3 = COL.txt,
}, bar)

local minBtn = make("TextButton", {
    Size = UDim2.fromOffset(22, 18), Position = UDim2.new(1, -26, 0, 3),
    BackgroundColor3 = COL.bg, Text = "-", Font = Enum.Font.GothamBold,
    TextSize = 14, TextColor3 = COL.txt, AutoButtonColor = true, BorderSizePixel = 0,
}, bar)

round(minBtn, 5)

local function makeRow(label, y, onToggle)
    make("TextLabel", {
        Size = UDim2.fromOffset(104, 22), Position = UDim2.fromOffset(8, y),
        BackgroundTransparency = 1, Text = label,
        TextXAlignment = Enum.TextXAlignment.Left, Font = Enum.Font.Gotham,
        TextSize = 11, TextColor3 = COL.txt,
    }, main)

    local b = make("TextButton", {
        Size = UDim2.fromOffset(46, 22), Position = UDim2.new(1, -54, 0, y),
        Font = Enum.Font.GothamBold, TextSize = 11, TextColor3 = Color3.new(1, 1, 1),
        AutoButtonColor = true, BorderSizePixel = 0, Text = "",
    }, main)

    round(b, 6)

    local function paint(state)
        b.Text = state and "ON" or "OFF"
        b.BackgroundColor3 = state and COL.on or COL.off
    end

    table.insert(conns, b.Activated:Connect(function() paint(onToggle()) end))
    return paint
end

makeRow("Auto ShiftLock Jump", 33, function()
    enabled = not enabled
    if not enabled then armed = false end
    return enabled
end)(enabled)

makeRow("Screen Dot", 59, function()
    dotEnabled = not dotEnabled
    dot.Visible = dotEnabled
    return dotEnabled
end)(dotEnabled)

make("TextLabel", {
    Size = UDim2.new(1, -16, 0, 14), Position = UDim2.new(0, 8, 1, -18),
    BackgroundTransparency = 1, Text = "Créditos: Markes",
    TextXAlignment = Enum.TextXAlignment.Left, Font = Enum.Font.Gotham,
    TextSize = 9, TextColor3 = COL.dim,
}, main)

local icon = make("TextButton", {
    Size = UDim2.fromOffset(34, 34), Position = main.Position, Visible = false,
    BackgroundColor3 = COL.bar, Text = "AS", Font = Enum.Font.GothamBold,
    TextSize = 12, TextColor3 = COL.txt, AutoButtonColor = true, BorderSizePixel = 0,
}, ui)

round(icon, 17)
make("UIStroke", {Color = COL.acc, Thickness = 1, Transparency = 0.3}, icon)

makeDraggable(bar, main)
local iconDrag = makeDraggable(icon, icon)

table.insert(conns, minBtn.Activated:Connect(function()
    icon.Position = main.Position
    main.Visible, icon.Visible = false, true
end))

table.insert(conns, icon.Activated:Connect(function()
    if iconDrag.moved then return end
    main.Position = icon.Position
    icon.Visible, main.Visible = false, true
end))

env.__ASLJ_CLEANUP = function()
    alive, armed = false, false
    pcall(function() RunService:UnbindFromRenderStep(NAME) end)
    for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
    if ui then pcall(function() ui:Destroy() end) end
end

print("[ASLJ] ativo | getconnections:", tostring(getconnections ~= nil),
      "| firesignal:", tostring(firesignal ~= nil))
