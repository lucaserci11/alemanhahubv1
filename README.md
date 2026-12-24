-- ALEMANHA HUB | GAKURAN AUTO PARRY REBUILD
-- Combat logic rebuilt from the supplied 2026-12-23 Gakuran dump.
-- The existing ALEMANHA HUB UI is preserved below this section.

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local ENV = (getgenv and getgenv()) or _G

if type(ENV.ALEMANHA_HUB_CLEANUP) == "function" then
    pcall(ENV.ALEMANHA_HUB_CLEANUP)
end

local Settings = {
    Enabled = false,
    ParryDistance = 15,
    ParryRotation = 180,
    CounterEnabled = false,
    CounterTrigger = "M1",
    CounterDelay = 2.0,
    CounterAttemptGap = 0.40,
    ParryLead = 0.060,
    ParryRetryWindow = 0.24,
    ParryRetryInterval = 0.025,
    MinimumParryGap = 0.035,
    BlockHold = 0.16,
    ThreatExtraReach = 10.0,
    HitboxScanInterval = 0.016,
    Debug = true,
}

local Connections = {}
local CharacterConnections = {}
local AttachedCharacters = setmetatable({}, { __mode = "k" })
local SeenTracks = setmetatable({}, { __mode = "k" })
local WatchingTracks = setmetatable({}, { __mode = "k" })
local TrackSequence = setmetatable({}, { __mode = "k" })
local NextTrackSequence = 0
local LastM1Authoritative = setmetatable({}, { __mode = "k" })
local LastAttackByAttacker = setmetatable({}, { __mode = "k" })
local LastParry = 0
local LastCounterAttempt = 0
local AutoBlockOwned = false
local BlockToken = 0
local CurrentParryContext = nil
local PendingCounters = {}
local SeenAttackKeys = {}
local SeenHitboxSwings = {}
local HitboxMotion = setmetatable({}, { __mode = "k" })
local LastCharacter = nil
local M2ControllerCache = nil
local M2ControllerType = nil
local CounterControllerWarned = false
local CounterFacingToken = 0
local isAttackThreatening

local function log(...)
    if Settings.Debug then
        print("[ALEMANHA HUB]", ...)
    end
end

local function safeDisconnect(connection)
    if connection then
        pcall(function()
            connection:Disconnect()
        end)
    end
end

local function keepConnection(connection)
    if connection then
        table.insert(Connections, connection)
    end
    return connection
end

local function keepCharacterConnection(character, connection)
    if not CharacterConnections[character] then
        CharacterConnections[character] = {}
    end
    table.insert(CharacterConnections[character], connection)
end

local function getCharacter()
    return LocalPlayer.Character
end

local function getRoot(character)
    if not character then
        return nil
    end
    local root = character:FindFirstChild("HumanoidRootPart")
    if root and root:IsA("BasePart") then
        return root
    end
    return nil
end

local function horizontal(vector)
    return Vector3.new(vector.X, 0, vector.Z)
end

local function getDistanceBetweenCharacters(a, b)
    local rootA = getRoot(a)
    local rootB = getRoot(b)
    if not rootA or not rootB then
        return math.huge
    end
    return (rootA.Position - rootB.Position).Magnitude
end

local function getDistance(attacker)
    return getDistanceBetweenCharacters(getCharacter(), attacker)
end

local function isInsideParryRotation(attacker)
    local rotation = math.clamp(tonumber(Settings.ParryRotation) or 180, 0, 360)
    if rotation >= 360 then
        return true
    end

    local localRoot = getRoot(getCharacter())
    local attackerRoot = getRoot(attacker)
    if not localRoot or not attackerRoot then
        return false
    end

    local toAttacker = horizontal(attackerRoot.Position - localRoot.Position)
    local look = horizontal(localRoot.CFrame.LookVector)
    if toAttacker.Magnitude < 0.001 or look.Magnitude < 0.001 then
        return true
    end

    local dot = math.clamp(look.Unit:Dot(toAttacker.Unit), -1, 1)
    local angle = math.deg(math.acos(dot))
    return angle <= rotation * 0.5
end

local function isValidCombatant(attacker, maxDistance)
    if not attacker or not attacker:IsA("Model") or attacker == getCharacter() then
        return false
    end
    if not attacker:IsDescendantOf(Workspace) then
        return false
    end
    local humanoid = attacker:FindFirstChildOfClass("Humanoid")
    if not humanoid or humanoid.Health <= 0 or not getRoot(attacker) then
        return false
    end
    if attacker:GetAttribute("Ragdoll") == true or attacker:GetAttribute("Dead") == true then
        return false
    end
    return getDistance(attacker) <= (maxDistance or Settings.ParryDistance)
end

local function isValidTarget(attacker)
    return isValidCombatant(attacker, Settings.ParryDistance)
        and isInsideParryRotation(attacker)
end

local function shouldParryAttack(attackKind)
    return Settings.Enabled == true
        or (Settings.CounterEnabled == true and Settings.CounterTrigger == attackKind)
end

local function shouldCounterAttack(attackKind)
    return Settings.CounterEnabled == true and Settings.CounterTrigger == attackKind
end

local function requirePath(root, names, timeout)
    local current = root
    for _, name in ipairs(names) do
        if not current then
            return nil
        end
        local ok, nextInstance = pcall(function()
            return current:WaitForChild(name, timeout or 8)
        end)
        if not ok then
            return nil
        end
        current = nextInstance
    end
    return current
end

local function safeRequire(instance)
    if not instance or not instance:IsA("ModuleScript") then
        return nil
    end
    local ok, result = pcall(require, instance)
    if ok then
        return result
    end
    warn("[ALEMANHA HUB] Module load failed:", instance:GetFullName(), result)
    return nil
end

-- Exact module locations confirmed by the supplied Gakuran dump.
local CombatClientRoot = ReplicatedStorage:WaitForChild("CombatSystemClient", 15)
local CombatFolder = CombatClientRoot and CombatClientRoot:WaitForChild("Combat", 15)
local BaseCombatFolder = CombatFolder and CombatFolder:WaitForChild("Base", 15)
local Block = safeRequire(BaseCombatFolder and BaseCombatFolder:FindFirstChild("Block"))
local Evasive = safeRequire(BaseCombatFolder and BaseCombatFolder:FindFirstChild("Evasive"))
local CombatAnimationUtils = safeRequire(requirePath(ReplicatedStorage, { "Shared", "Utils", "CombatAnimationUtils" }, 15))
local CombatAwakenedUtils = safeRequire(requirePath(ReplicatedStorage, { "Shared", "Utils", "CombatAwakenedUtils" }, 15))
local CombatStepUtils = safeRequire(requirePath(ReplicatedStorage, { "Shared", "Utils", "CombatStepUtils" }, 15))
local CombatUtils = safeRequire(requirePath(ReplicatedStorage, { "Packages", "CombatUtils" }, 15))
local CombatConfig = safeRequire(requirePath(ReplicatedStorage, { "Shared", "Config", "CombatConfig" }, 15))
local Balance1219 = safeRequire(requirePath(ReplicatedStorage, { "Shared", "Config", "Balance1219" }, 15))
local CombatPingAnimUtils = safeRequire(requirePath(ReplicatedStorage, { "Shared", "Utils", "CombatPingAnimUtils" }, 15))

if type(Block) ~= "table" or type(Block.Block) ~= "function" or type(Block.Unblock) ~= "function" then
    warn("[ALEMANHA HUB] Gakuran Block module is unavailable. Auto Parry cannot execute.")
end

local function getStyleInfo(character)
    local style = "basic"
    if CombatAnimationUtils and type(CombatAnimationUtils.GetCombatStyleForCharacter) == "function" then
        local ok, result = pcall(CombatAnimationUtils.GetCombatStyleForCharacter, character)
        if ok and type(result) == "string" and result ~= "" then
            style = string.lower(result)
        end
    end

    local configKey = style
    if CombatAwakenedUtils and type(CombatAwakenedUtils.ConfigKey) == "function" then
        local ok, result = pcall(CombatAwakenedUtils.ConfigKey, character, style)
        if ok and type(result) == "string" and result ~= "" then
            configKey = string.lower(result)
        end
    end
    return style, configKey
end

local function getStyleConfig(configKey, style)
    if not CombatConfig then
        return nil
    end
    if type(CombatConfig.GetStyleConfig) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleConfig, configKey)
        if ok and type(result) == "table" then
            return result
        end
        ok, result = pcall(CombatConfig.GetStyleConfig, style)
        if ok and type(result) == "table" then
            return result
        end
    end
    if type(CombatConfig.Styles) == "table" then
        return CombatConfig.Styles[configKey] or CombatConfig.Styles[style]
    end
    return nil
end

local function getAttackAnimationFolders(character, style)
    local folders, seen = {}, {}
    local function add(folder)
        if folder and folder:IsA("Folder") and not seen[folder] then
            seen[folder] = true
            table.insert(folders, folder)
        end
    end

    if CombatAnimationUtils and type(CombatAnimationUtils.GetCombatAnimsFolderForCharacter) == "function" then
        local ok, folder = pcall(CombatAnimationUtils.GetCombatAnimsFolderForCharacter, character)
        if ok then
            add(folder)
        end
    end
    if CombatAwakenedUtils and type(CombatAwakenedUtils.GetAnimsFolder) == "function" then
        local ok, folder = pcall(CombatAwakenedUtils.GetAnimsFolder, style)
        if ok then
            add(folder)
        end
    end
    return folders
end

local function normalizeAnimationId(value)
    if type(value) ~= "string" then
        return ""
    end
    return string.match(value, "%d+") or value
end

local M1AnimationSteps = {
    ["1stm1"] = 1,
    ["2ndm1"] = 2,
    ["3rdm1"] = 3,
    ["4thm1"] = 4,
}

local function getM1AnimationStep(character, animation)
    if not animation then
        return nil
    end
    local name = string.lower(animation.Name or "")
    if M1AnimationSteps[name] then
        return M1AnimationSteps[name]
    end
    local wantedId = normalizeAnimationId(animation.AnimationId)
    if wantedId == "" then
        return nil
    end
    local style = getStyleInfo(character)
    for _, folder in ipairs(getAttackAnimationFolders(character, style)) do
        for _, item in ipairs(folder:GetDescendants()) do
            if item:IsA("Animation") and normalizeAnimationId(item.AnimationId) == wantedId then
                return M1AnimationSteps[string.lower(item.Name)]
            end
        end
    end
    return nil
end

local function getM1StepFromAnimationId(character, animationId)
    local wantedId = normalizeAnimationId(animationId)
    if wantedId == "" then
        return 1
    end
    local style = getStyleInfo(character)
    for _, folder in ipairs(getAttackAnimationFolders(character, style)) do
        for _, item in ipairs(folder:GetDescendants()) do
            if item:IsA("Animation") and normalizeAnimationId(item.AnimationId) == wantedId then
                return M1AnimationSteps[string.lower(item.Name)] or 1
            end
        end
    end
    return 1
end

local function getAttackSpeedMultiplier(character)
    if CombatUtils and type(CombatUtils.GetCharacterAttackSpeedMultiplier) == "function" then
        local ok, result = pcall(CombatUtils.GetCharacterAttackSpeedMultiplier, character)
        if ok and type(result) == "number" and result > 0 then
            return result
        end
    end
    return 1
end

-- Mirrors CombatConfig.GetScaledStyleM1HitboxDelay and the M1 animation speed
-- calculation found in the supplied dump. The server M1Windup timestamp takes
-- precedence whenever it is available.
local function getM1RemainingDelay(character, track, comboStep)
    local style, configKey = getStyleInfo(character)
    local attackSpeed = getAttackSpeedMultiplier(character)
    local styleAnimSpeed = 1
    local scaledDelay

    if CombatConfig and type(CombatConfig.GetStyleM1AnimSpeed) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleM1AnimSpeed, style, comboStep, attackSpeed)
        if not ok or type(result) ~= "number" then
            ok, result = pcall(CombatConfig.GetStyleM1AnimSpeed, configKey, comboStep, attackSpeed)
        end
        if ok and type(result) == "number" and result > 0 then
            styleAnimSpeed = result
        end
    end

    if CombatConfig and type(CombatConfig.GetScaledStyleM1HitboxDelay) == "function" then
        local ok, result = pcall(CombatConfig.GetScaledStyleM1HitboxDelay, style, comboStep, attackSpeed)
        if not ok or type(result) ~= "number" then
            ok, result = pcall(CombatConfig.GetScaledStyleM1HitboxDelay, configKey, comboStep, attackSpeed)
        end
        if ok and type(result) == "number" then
            scaledDelay = result
        end
    end

    if type(scaledDelay) ~= "number" then
        local styleConfig = getStyleConfig(style, style) or {}
        local baseDelay = CombatConfig and CombatConfig.M1 and CombatConfig.M1.DefaultHitboxDelay or 0.32
        if type(styleConfig.M1HitboxDelay) == "number" then
            baseDelay = styleConfig.M1HitboxDelay
        end
        local offsets = styleConfig.M1HitboxDelayOffsets
        local offset = type(offsets) == "table" and offsets[comboStep] or 0
        scaledDelay = math.max(0, baseDelay + (type(offset) == "number" and offset or 0)) / attackSpeed
    end

    local expectedTrackSpeed = attackSpeed * styleAnimSpeed
    local actualSpeed = 1
    local timePosition = 0
    pcall(function()
        if type(track.Speed) == "number" and track.Speed > 0.05 then
            actualSpeed = track.Speed
        end
        if type(track.TimePosition) == "number" and track.TimePosition >= 0 then
            timePosition = track.TimePosition
        end
    end)
    if actualSpeed <= 0.05 then
        actualSpeed = expectedTrackSpeed
    end

    local hitboxTrackTime = scaledDelay * expectedTrackSpeed
    return math.max(0, (hitboxTrackTime - timePosition) / math.max(actualSpeed, 0.05))
end

local function isM2AnimationName(name)
    local lowerName = string.lower(name or "")
    if lowerName == "m2" or lowerName == "m2miss" or lowerName == "momentumm2" then
        return true
    end
    if string.match(lowerName, "^m2[%w_]*$") then
        return not (string.find(lowerName, "success", 1, true)
            or string.find(lowerName, "victim", 1, true)
            or string.find(lowerName, "ehit", 1, true))
    end
    return false
end

local function isM2Track(character, track)
    local animation
    local ok = pcall(function()
        animation = track.Animation
    end)
    if not ok or not animation then
        return false
    end

    local style, configKey = getStyleInfo(character)
    local wantedId = normalizeAnimationId(animation.AnimationId)
    local validNames = { m2 = true, m2miss = true, momentumm2 = true }
    local folders = getAttackAnimationFolders(character, style)

    if CombatConfig and type(CombatConfig.GetStyleM2Variants) == "function" then
        local success, variants = pcall(CombatConfig.GetStyleM2Variants, configKey)
        if not success or type(variants) ~= "table" then
            success, variants = pcall(CombatConfig.GetStyleM2Variants, style)
        end
        if success and type(variants) == "table" then
            for _, variant in pairs(variants) do
                if type(variant) == "table" and type(variant.Anim) == "string" then
                    validNames[string.lower(variant.Anim)] = true
                end
            end
        end
    end

    local styleConfig = getStyleConfig(configKey, style) or {}
    local chain = styleConfig.M2ChainAnim
    if type(chain) == "table" and type(chain.Anim) == "string" then
        validNames[string.lower(chain.Anim)] = true
    end

    if validNames[string.lower(animation.Name or "")] then
        return true
    end

    if wantedId ~= "" then
        for _, folder in ipairs(folders) do
            for _, item in ipairs(folder:GetDescendants()) do
                if item:IsA("Animation") and normalizeAnimationId(item.AnimationId) == wantedId then
                    local itemName = string.lower(item.Name)
                    if validNames[itemName] or isM2AnimationName(itemName) then
                        return true
                    end
                end
            end
        end
    end

    return false
end

-- Uses style/awakened M2 delays and every configured multi-hit delay from the dump.
local function getM2RemainingDelays(character, track)
    local style, configKey = getStyleInfo(character)
    local speed, timePosition = 1, 0
    pcall(function()
        if type(track.Speed) == "number" and track.Speed > 0.05 then
            speed = track.Speed
        end
        if type(track.TimePosition) == "number" and track.TimePosition >= 0 then
            timePosition = track.TimePosition
        end
    end)

    local variantId
    if CombatStepUtils and type(CombatStepUtils.ResolveM2VariantId) == "function" then
        local ok, result = pcall(CombatStepUtils.ResolveM2VariantId, style, character)
        if ok then
            variantId = result
        end
    end

    local hakariDouble = style == "hakari" and character:GetAttribute("HakariM2DoubleWindow") == true
    local delays
    if CombatConfig and type(CombatConfig.GetStyleM2MultiHitDelays) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleM2MultiHitDelays, configKey)
        if not ok or type(result) ~= "table" then
            ok, result = pcall(CombatConfig.GetStyleM2MultiHitDelays, style)
        end
        if ok and type(result) == "table" and #result >= 2 then
            delays = result
        end
    end

    if not delays then
        local baseDelay = CombatConfig and CombatConfig.M2 and CombatConfig.M2.DefaultHitboxDelay or 0.30
        if CombatConfig and type(CombatConfig.GetStyleM2HitboxDelay) == "function" then
            local ok, result = pcall(CombatConfig.GetStyleM2HitboxDelay, configKey, hakariDouble, variantId)
            if not ok or type(result) ~= "number" then
                ok, result = pcall(CombatConfig.GetStyleM2HitboxDelay, style, hakariDouble, variantId)
            end
            if ok and type(result) == "number" then
                baseDelay = result
            end
        else
            local styleConfig = getStyleConfig(configKey, style) or {}
            if type(styleConfig.M2HitboxDelay) == "number" then
                baseDelay = styleConfig.M2HitboxDelay
            end
        end
        delays = { baseDelay }
    end

    local remaining = {}
    local elapsed = timePosition / math.max(speed, 0.05)
    for index, hitDelay in ipairs(delays) do
        if type(hitDelay) == "number" and hitDelay >= 0 then
            local scaled = hitDelay / math.max(speed, 0.05)
            if CombatConfig and type(CombatConfig.GetScaledHitboxDelay) == "function" then
                local ok, result = pcall(CombatConfig.GetScaledHitboxDelay, hitDelay, speed)
                if ok and type(result) == "number" then
                    scaled = result
                end
            end
            local left = scaled - elapsed
            if left >= -0.08 then
                table.insert(remaining, { index = index, seconds = math.max(0, left) })
            end
        end
    end
    return remaining
end

local function getAttackHitbox(attacker, attackKind, comboStep)
    local style, configKey = getStyleInfo(attacker)
    local styleConfig = getStyleConfig(configKey, style) or {}
    local characterHeight
    if CombatUtils and type(CombatUtils.GetCharacterHeight) == "function" then
        local ok, result = pcall(CombatUtils.GetCharacterHeight, attacker)
        if ok then
            characterHeight = result
        end
    end

    local sizeMultiplier, offsetMultiplier = 1, 1
    if CombatUtils and characterHeight ~= nil then
        if type(CombatUtils.GetHitboxSizeMultiplier) == "function" then
            local ok, result = pcall(CombatUtils.GetHitboxSizeMultiplier, characterHeight)
            if ok and type(result) == "number" and result > 0 then
                sizeMultiplier = result
            end
        end
        if type(CombatUtils.GetHitboxOffsetMultiplier) == "function" then
            local ok, result = pcall(CombatUtils.GetHitboxOffsetMultiplier, characterHeight)
            if ok and type(result) == "number" and result > 0 then
                offsetMultiplier = result
            end
        end
    end

    local hitboxSize = Vector3.new(4, 4, 4) * sizeMultiplier
    local forwardOffset = 0
    local stepStuds = 0

    if attackKind == "M1" then
        local reachMultiplier = 1
        if Balance1219 and type(Balance1219.M1Reach) == "function" then
            local ok, result = pcall(Balance1219.M1Reach, style, comboStep or 1)
            if ok and type(result) == "number" and result > 0 then
                reachMultiplier = result
            end
        end
        hitboxSize = Vector3.new(4, 4, 4) * sizeMultiplier
        hitboxSize = hitboxSize * Vector3.new(1, 1, reachMultiplier)

        if CombatConfig and type(CombatConfig.GetStyleHitboxForwardOffset) == "function" then
            local ok, result = pcall(CombatConfig.GetStyleHitboxForwardOffset, style, "M1")
            if not ok or type(result) ~= "number" then
                ok, result = pcall(CombatConfig.GetStyleHitboxForwardOffset, configKey, "M1")
            end
            if ok and type(result) == "number" then
                forwardOffset = result * offsetMultiplier * reachMultiplier
            end
        else
            forwardOffset = 4 * offsetMultiplier * reachMultiplier
        end

        if CombatUtils and type(CombatUtils.ExtendMeleeHitbox) == "function" then
            local ok, extendedSize, extendedOffset = pcall(CombatUtils.ExtendMeleeHitbox, attacker, hitboxSize, forwardOffset)
            if ok and typeof(extendedSize) == "Vector3" and type(extendedOffset) == "number" then
                hitboxSize, forwardOffset = extendedSize, extendedOffset
            end
        end

        if CombatConfig and type(CombatConfig.GetStyleM1StepForwardStuds) == "function" then
            local ok, result = pcall(CombatConfig.GetStyleM1StepForwardStuds, style, comboStep or 1)
            if not ok or type(result) ~= "number" then
                ok, result = pcall(CombatConfig.GetStyleM1StepForwardStuds, configKey, comboStep or 1)
            end
            if ok and type(result) == "number" then
                stepStuds = math.max(0, result)
            end
        end
    else
        if styleConfig.M2NoHitbox == true then
            return nil
        end
        if typeof(styleConfig.M2HitboxSize) == "Vector3" then
            hitboxSize = styleConfig.M2HitboxSize * sizeMultiplier
        end

        if CombatConfig and type(CombatConfig.GetStyleHitboxForwardOffset) == "function" then
            local ok, result = pcall(CombatConfig.GetStyleHitboxForwardOffset, configKey, "M2")
            if ok and type(result) == "number" then
                forwardOffset = result * offsetMultiplier
            else
                forwardOffset = 3 * offsetMultiplier
            end
        else
            forwardOffset = 3 * offsetMultiplier
        end

        if attacker:GetAttribute("Sprinting") == true and typeof(styleConfig.M2SprintHitboxSize) == "Vector3" then
            hitboxSize = styleConfig.M2SprintHitboxSize * sizeMultiplier
            if type(styleConfig.M2SprintHitboxForwardOffset) == "number" then
                forwardOffset = styleConfig.M2SprintHitboxForwardOffset * offsetMultiplier
            end
        elseif CombatStepUtils and type(CombatStepUtils.ResolveM2VariantId) == "function"
            and CombatConfig and type(CombatConfig.GetStyleM2Variant) == "function" then
            local okVariant, variantId = pcall(CombatStepUtils.ResolveM2VariantId, style, attacker)
            if okVariant and variantId then
                local okConfig, variantConfig = pcall(CombatConfig.GetStyleM2Variant, configKey, variantId)
                if not okConfig or type(variantConfig) ~= "table" then
                    okConfig, variantConfig = pcall(CombatConfig.GetStyleM2Variant, style, variantId)
                end
                if okConfig and type(variantConfig) == "table" then
                    if typeof(variantConfig.HitboxSize) == "Vector3" then
                        hitboxSize = variantConfig.HitboxSize * sizeMultiplier
                    end
                    if type(variantConfig.HitboxForwardOffset) == "number" then
                        forwardOffset = variantConfig.HitboxForwardOffset * offsetMultiplier
                    end
                end
            end
        end

        if CombatConfig and type(CombatConfig.GetStyleM2StepForwardStuds) == "function" then
            local ok, result = pcall(CombatConfig.GetStyleM2StepForwardStuds, configKey)
            if ok and type(result) == "number" then
                stepStuds = math.max(0, result)
            end
        elseif type(styleConfig.M2StepForwardStuds) == "number" then
            stepStuds = math.max(0, styleConfig.M2StepForwardStuds)
        end
    end

    return hitboxSize, forwardOffset, stepStuds
end

local function isAttackAimedAtLocalPlayer(attacker, attackKind, remainingSeconds, comboStep)
    local localRoot = getRoot(getCharacter())
    local attackerRoot = getRoot(attacker)
    if not localRoot or not attackerRoot then
        return false
    end

    local hitboxSize, forwardOffset, stepStuds = getAttackHitbox(attacker, attackKind, comboStep)
    if not hitboxSize then
        return false
    end

    local horizon = math.clamp(type(remainingSeconds) == "number" and remainingSeconds or 0.12, 0, 0.55)
    local attackerPosition = attackerRoot.Position + horizontal(attackerRoot.AssemblyLinearVelocity) * horizon
    local localPosition = localRoot.Position + horizontal(localRoot.AssemblyLinearVelocity) * horizon
    local toTarget = horizontal(localPosition - attackerPosition)
    if toTarget.Magnitude < 0.001 then
        return true
    end

    local look = horizontal(attackerRoot.CFrame.LookVector)
    if look.Magnitude < 0.001 then
        return false
    end
    look = look.Unit

    local forwardDistance = toTarget:Dot(look)
    local lateral = (toTarget - look * forwardDistance).Magnitude
    local predictedStep = stepStuds
    if remainingSeconds > 0.22 then
        predictedStep = predictedStep * 0.65
    end

    -- The dump's configured hitbox geometry is the base. This extra lead covers
    -- the attacker's step-forward and replication delay, while the user-set
    -- ParryDistance remains a hard outer radius.
    local forwardReach = forwardOffset + hitboxSize.Z * 0.5 + predictedStep + Settings.ThreatExtraReach
    forwardReach = math.min(forwardReach, Settings.ParryDistance)
    local sideReach = math.max(4.5, hitboxSize.X * 0.5 + 3.25)
    local heightDifference = math.abs(localRoot.Position.Y - attackerRoot.Position.Y)

    return forwardDistance >= -1.5
        and forwardDistance <= forwardReach
        and lateral <= sideReach
        and heightDifference <= 7.5
end

local function hasCharacterOverlap(boxCFrame, boxSize, localCharacter)
    local ok, parts = pcall(function()
        local overlap = OverlapParams.new()
        overlap.FilterType = Enum.RaycastFilterType.Include
        overlap.FilterDescendantsInstances = { localCharacter }
        overlap.MaxParts = 80
        return Workspace:GetPartBoundsInBox(boxCFrame, boxSize, overlap)
    end)
    if not ok or type(parts) ~= "table" then
        return false
    end
    for _, part in ipairs(parts) do
        if part:IsA("BasePart") and part:IsDescendantOf(localCharacter) then
            return true
        end
    end
    return false
end

local function isPredictedStyleHitboxThreatening(attacker, attackKind, remainingSeconds, comboStep)
    local localCharacter = getCharacter()
    local localRoot = getRoot(localCharacter)
    local attackerRoot = getRoot(attacker)
    if not localCharacter or not localRoot or not attackerRoot then
        return false
    end

    local hitboxSize, forwardOffset, stepStuds = getAttackHitbox(attacker, attackKind, comboStep)
    if not hitboxSize then
        return false
    end

    local horizon = math.clamp(type(remainingSeconds) == "number" and remainingSeconds or 0.12, 0, 0.55)
    local attackerVelocity = horizontal(attackerRoot.AssemblyLinearVelocity)
    local localVelocity = horizontal(localRoot.AssemblyLinearVelocity)
    local predictedAttacker = attackerRoot.Position + attackerVelocity * horizon
    local predictedLocal = localRoot.Position + localVelocity * horizon
    local predictedStep = stepStuds
    if remainingSeconds <= 0.22 then
        predictedStep = predictedStep * 0.8
    else
        predictedStep = predictedStep * 0.55
    end

    local boxCFrame = CFrame.new(predictedAttacker + attackerRoot.CFrame.LookVector * predictedStep - localVelocity * horizon)
        * attackerRoot.CFrame.Rotation
        * CFrame.new(0, 0, -forwardOffset)
    local expandedSize = hitboxSize + Vector3.new(0.55, 0.65, 1.15)
    if hasCharacterOverlap(boxCFrame, expandedSize, localCharacter) then
        return true
    end

    -- More tolerant directional prediction is used when the exact box is still
    -- approaching; it prevents the narrow overlap query from discarding valid
    -- M1/M2 windups too early.
    return isAttackAimedAtLocalPlayer(attacker, attackKind, remainingSeconds, comboStep)
end

local function isReplicatedHitboxThreatening(attacker, hitboxPart)
    if not hitboxPart or not hitboxPart:IsA("BasePart") or not hitboxPart:IsDescendantOf(Workspace) then
        return false
    end
    if not isValidTarget(attacker) then
        return false
    end

    local localCharacter = getCharacter()
    local localRoot = getRoot(localCharacter)
    if not localCharacter or not localRoot then
        return false
    end

    local now = os.clock()
    local previous = HitboxMotion[hitboxPart]
    local estimatedVelocity = hitboxPart.AssemblyLinearVelocity
    if previous and now > previous.time then
        local delta = hitboxPart.Position - previous.position
        local measured = delta / (now - previous.time)
        if measured.Magnitude < 180 then
            estimatedVelocity = measured
        end
    end
    HitboxMotion[hitboxPart] = { position = hitboxPart.Position, time = now }

    local horizon = 0.11
    local relativeVelocity = estimatedVelocity - localRoot.AssemblyLinearVelocity
    local projectedCFrame = hitboxPart.CFrame + relativeVelocity * horizon
    local projectedSize = hitboxPart.Size + Vector3.new(0.65, 0.75, 1.25)
    if hasCharacterOverlap(projectedCFrame, projectedSize, localCharacter) then
        return true
    end

    local relative = projectedCFrame:PointToObjectSpace(localRoot.Position)
    local half = projectedSize * 0.5 + localRoot.Size * 0.5 + Vector3.new(0.45, 1.25, 0.45)
    local closeToBox = math.abs(relative.X) <= half.X
        and math.abs(relative.Y) <= half.Y
        and math.abs(relative.Z) <= half.Z
    if closeToBox then
        return true
    end

    local attackKind = hitboxPart:GetAttribute("AttackName")
    return (attackKind == "M1" or attackKind == "M2")
        and isAttackAimedAtLocalPlayer(attacker, attackKind, 0.05, 1)
end

isAttackThreatening = function(attacker, attackKind, remainingSeconds, comboStep, replicatedHitbox)
    if not isValidTarget(attacker) then
        return false
    end
    if replicatedHitbox then
        local ownerName = replicatedHitbox:GetAttribute("Owner")
        local hitboxAttack = replicatedHitbox:GetAttribute("AttackName")
        if ownerName ~= attacker.Name or hitboxAttack ~= attackKind then
            return false
        end
        return isReplicatedHitboxThreatening(attacker, replicatedHitbox)
    end
    return isPredictedStyleHitboxThreatening(attacker, attackKind, remainingSeconds, comboStep)
end

local function canStartParry()
    if not shouldParryAttack("M1") and not shouldParryAttack("M2") then
        return false
    end
    if type(Block) ~= "table" or type(Block.Block) ~= "function" or type(Block.Unblock) ~= "function" then
        return false
    end

    local character = getCharacter()
    if not character or not character.Parent then
        return false
    end
    if character:GetAttribute("Equip") ~= true
        or character:GetAttribute("BlockCooldown") == true
        or character:GetAttribute("GuardBroken") == true
        or character:GetAttribute("Ragdoll") == true
        or character:GetAttribute("ParryWindowDisabled") == true
        or character:GetAttribute("SpecTimeSlowed") == true
        or character:GetAttribute("Grappling") == true
        or character:GetAttribute("Greenzone") == true
        or character:GetAttribute("RpCombatLocked") == true
        or character:GetAttribute("StaffModPeaceMode") == true
        or character:GetAttribute("Downed") == true then
        return false
    end
    if character:GetAttribute("M1") == true or character:GetAttribute("CantAnything") == true then
        if character:GetAttribute("Parried") ~= true and character:GetAttribute("GrappleExit") ~= true then
            return false
        end
    end
    if character:GetAttribute("Stunned") == true
        and character:GetAttribute("Parried") ~= true
        and character:GetAttribute("GrappleExit") ~= true then
        return false
    end

    local states = character:FindFirstChild("States")
    if states then
        local carried = states:FindFirstChild("BeingCarried")
        local gripped = states:FindFirstChild("BeingGripped")
        if (carried and carried:IsA("ObjectValue") and carried.Value ~= nil)
            or (gripped and gripped:IsA("ObjectValue") and gripped.Value ~= nil) then
            return false
        end
    end

    if Evasive and type(Evasive.IsDashActive) == "function" then
        local ok, active = pcall(Evasive.IsDashActive)
        if ok and active then
            return false
        end
    end

    if character:GetAttribute("Blocking") == true and not AutoBlockOwned then
        return false
    end
    return true
end

local function findAttackerByCharacterName(characterName)
    if type(characterName) ~= "string" or characterName == "" then
        return nil
    end
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local character = player.Character
            if character and (character.Name == characterName or player.Name == characterName) then
                return character
            end
        end
    end
    local model = Workspace:FindFirstChild(characterName)
    if model and model:IsA("Model") and model ~= getCharacter() then
        return model
    end
    return nil
end

local function makeAttackKey(attacker, attackKind, suffix)
    return tostring(attacker) .. "\001" .. attackKind .. "\001" .. tostring(suffix)
end

local function getTrackSequenceKey(track)
    local sequence = TrackSequence[track]
    if not sequence then
        NextTrackSequence = NextTrackSequence + 1
        sequence = NextTrackSequence
        TrackSequence[track] = sequence
    end
    return "track:" .. tostring(sequence)
end

local function pruneAttackCaches()
    local now = os.clock()
    for key, timestamp in pairs(SeenAttackKeys) do
        if now - timestamp > 3 then
            SeenAttackKeys[key] = nil
        end
    end
    for key, timestamp in pairs(SeenHitboxSwings) do
        if now - timestamp > 5 then
            SeenHitboxSwings[key] = nil
        end
    end
end

local function getLocalM2Controller()
    local character = getCharacter()
    if not character then
        return nil
    end
    local playerData = character:FindFirstChild("PlayerData")
    local combatType = playerData and playerData:GetAttribute("CombatType")
    if type(combatType) ~= "string" or combatType == "" then
        combatType = "Base"
    end
    if M2ControllerCache and M2ControllerType == combatType then
        return M2ControllerCache
    end

    local styleFolder = CombatFolder and CombatFolder:FindFirstChild(combatType)
    if not styleFolder then
        styleFolder = BaseCombatFolder
    end
    local m2Module = styleFolder and styleFolder:FindFirstChild("M2")
    if not m2Module or not m2Module:IsA("ModuleScript") then
        m2Module = BaseCombatFolder and BaseCombatFolder:FindFirstChild("M2")
    end
    local controller = safeRequire(m2Module)
    if type(controller) == "table" and type(controller.OnM2Activated) == "function" then
        M2ControllerCache = controller
        M2ControllerType = combatType
        CounterControllerWarned = false
        return controller
    end
    return nil
end

local function canRequestNativeM2(character)
    if not character or not character.Parent then
        return false
    end
    if character:GetAttribute("SpecTimeSlowed") == true
        or character:GetAttribute("M2Cooldown") == true
        or character:GetAttribute("CombatAttacking") == true
        or character:GetAttribute("GuardBroken") == true
        or character:GetAttribute("Stunned") == true
        or character:GetAttribute("Ragdoll") == true
        or character:GetAttribute("Blocking") == true
        or character:GetAttribute("ParryAttackLockout") == true
        or character:GetAttribute("BlockAttackLockout") == true
        or character:GetAttribute("GrappleWinnerStun") == true
        or character:GetAttribute("Grappling") == true
        or character:GetAttribute("Equip") == false
        or character:GetAttribute("Greenzone") == true
        or character:GetAttribute("RpCombatLocked") == true then
        return false
    end
    if character:GetAttribute("CantAnything") == true and character:GetAttribute("CombatRecovery") ~= true then
        return false
    end
    local swingActiveUntil = character:GetAttribute("SwingActiveUntil")
    if type(swingActiveUntil) == "number" and os.clock() < swingActiveUntil then
        return false
    end
    return true
end

local function performAutoCounter(pending)
    if not pending or pending.cancelled or pending.fired or not Settings.CounterEnabled then
        return
    end
    if Settings.CounterTrigger ~= pending.attackKind then
        pending.cancelled = true
        PendingCounters[pending.key] = nil
        return
    end

    local attacker = pending.attacker
    if not isValidCombatant(attacker, math.max(Settings.ParryDistance + 5, 20)) then
        log("Auto Counter cancelled: attacker left range.")
        pending.cancelled = true
        PendingCounters[pending.key] = nil
        return
    end

    local character = getCharacter()
    local root = getRoot(character)
    local targetRoot = getRoot(attacker)
    if not character or not root or not targetRoot then
        pending.cancelled = true
        PendingCounters[pending.key] = nil
        return
    end

    local gapRemaining = Settings.CounterAttemptGap - (os.clock() - LastCounterAttempt)
    if gapRemaining > 0 then
        if os.clock() < (pending.counterRetryUntil or 0) then
            task.delay(gapRemaining, function()
                performAutoCounter(pending)
            end)
        else
            pending.cancelled = true
            PendingCounters[pending.key] = nil
        end
        return
    end

    if not canRequestNativeM2(character) then
        if os.clock() < (pending.counterRetryUntil or 0) then
            task.delay(0.08, function()
                performAutoCounter(pending)
            end)
        else
            log("Auto Counter skipped: native M2 is still locked by the game.")
            pending.cancelled = true
            PendingCounters[pending.key] = nil
        end
        return
    end

    local controller = getLocalM2Controller()
    if not controller then
        if not CounterControllerWarned then
            CounterControllerWarned = true
            warn("[ALEMANHA HUB] Native M2 controller was not found for the current CombatType.")
        end
        pending.cancelled = true
        PendingCounters[pending.key] = nil
        return
    end

    local flatOffset = horizontal(targetRoot.Position - root.Position)
    if flatOffset.Magnitude < 0.001 then
        pending.cancelled = true
        PendingCounters[pending.key] = nil
        return
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local previousAutoRotate = humanoid and humanoid.AutoRotate
    if humanoid then
        humanoid.AutoRotate = false
    end
    root.CFrame = CFrame.lookAt(root.Position, root.Position + flatOffset.Unit)
    CounterFacingToken = CounterFacingToken + 1
    local facingToken = CounterFacingToken

    local ok, err = pcall(controller.OnM2Activated)
    if ok then
        pending.fired = true
        LastCounterAttempt = os.clock()
        log("Auto Counter: native M2 requested after confirmed parry (2s delay).")
    else
        warn("[ALEMANHA HUB] Native M2 request failed:", err)
    end

    task.delay(0.65, function()
        if CounterFacingToken == facingToken and humanoid and humanoid.Parent then
            pcall(function()
                humanoid.AutoRotate = previousAutoRotate
            end)
        end
    end)

    if pending.fired or not ok then
        PendingCounters[pending.key] = nil
    end
end

local function confirmCounterParry(context)
    if not context or not context.pending or context.pending.cancelled or context.pending.confirmed then
        return
    end
    local pending = context.pending
    if not Settings.CounterEnabled or Settings.CounterTrigger ~= pending.attackKind then
        pending.cancelled = true
        PendingCounters[pending.key] = nil
        return
    end

    pending.confirmed = true
    pending.confirmedAt = os.clock()
    pending.counterRetryUntil = pending.confirmedAt + Settings.CounterDelay + 1.0
    log("Auto Counter: PerfectBlocking confirmed; M2 scheduled in", Settings.CounterDelay, "seconds.")

    task.delay(Settings.CounterDelay, function()
        if pending.cancelled or not Settings.CounterEnabled or Settings.CounterTrigger ~= pending.attackKind then
            PendingCounters[pending.key] = nil
            return
        end
        pending.counterRetryUntil = os.clock() + 0.85
        performAutoCounter(pending)
    end)
end

local function onLocalPerfectBlockingChanged(character)
    if character ~= getCharacter() then
        return
    end

    local context = CurrentParryContext
    if not context or context.confirmed then
        return
    end

    local isPerfectBlocking = character:GetAttribute("PerfectBlocking") == true
    if not isPerfectBlocking then
        -- If a previous perfect-block flag was already active when this new
        -- parry was requested, wait for it to reset before accepting the next rise.
        if context.waitingForReset then
            context.waitingForReset = false
        end
        return
    end

    if context.waitingForReset then
        return
    end

    if os.clock() - context.attemptAt <= 0.85 then
        context.confirmed = true
        confirmCounterParry(context)
    end
end

local function watchLocalCharacter(character)
    if not character or LastCharacter == character then
        return
    end
    LastCharacter = character
    AutoBlockOwned = false
    LastParry = 0
    CurrentParryContext = nil
    M2ControllerCache = nil
    M2ControllerType = nil

    keepCharacterConnection(character, character:GetAttributeChangedSignal("PerfectBlocking"):Connect(function()
        onLocalPerfectBlockingChanged(character)
    end))
end

local function canStartCounterForAttack(attackKind)
    return shouldCounterAttack(attackKind)
end

local function attemptParry(attacker, attackKind, remainingAtAttempt, comboStep, swingKey, pending, replicatedHitbox)
    if not shouldParryAttack(attackKind) or not isValidTarget(attacker) then
        return false
    end
    if type(isAttackThreatening) ~= "function" then
        return false
    end
    local threatening = isAttackThreatening(attacker, attackKind, remainingAtAttempt, comboStep, replicatedHitbox)
    if not threatening and replicatedHitbox then
        -- The server may destroy a replicated hitbox between Heartbeat and this
        -- task. Fall back to the style-configured prediction for that same swing.
        threatening = isAttackThreatening(attacker, attackKind, remainingAtAttempt, comboStep, nil)
    end
    if not threatening then
        return false
    end
    if not canStartParry() then
        return false
    end

    local now = os.clock()
    if now - LastParry < Settings.MinimumParryGap then
        return false
    end

    local character = getCharacter()
    if not character then
        return false
    end

    -- Block.Block() is the native path from the dump. Unblock first so each
    -- swing gets a fresh server timestamp instead of reusing an old held block.
    if AutoBlockOwned then
        pcall(Block.Unblock)
        AutoBlockOwned = false
    end

    local wasPerfectBlocking = character:GetAttribute("PerfectBlocking") == true
    local context = {
        pending = pending,
        attacker = attacker,
        attackKind = attackKind,
        attemptAt = now,
        confirmed = false,
        swingKey = swingKey,
    }
    CurrentParryContext = context
    if wasPerfectBlocking then
        context.waitingForReset = true
    end

    local ok, err = pcall(Block.Block)
    if not ok then
        warn("[ALEMANHA HUB] Native Block.Block failed:", err)
        if CurrentParryContext == context then
            CurrentParryContext = nil
        end
        return false
    end
    local isBlocking = character:GetAttribute("Blocking") == true
    local usedBufferedParry = character:GetAttribute("ParryBuffered") == true
    local alreadyPerfect = character:GetAttribute("PerfectBlocking") == true
    if not isBlocking and not (usedBufferedParry and not alreadyPerfect) then
        log("Native Block controller rejected the parry attempt.")
        if CurrentParryContext == context then
            CurrentParryContext = nil
        end
        return false
    end

    LastParry = now
    -- Own this activation even when the native buffered-parry path temporarily
    -- leaves Blocking unset; Unblock resets the module's timestamp for next swing.
    AutoBlockOwned = true
    BlockToken = BlockToken + 1
    local thisToken = BlockToken
    log("Parry request sent:", attackKind, "from", attacker.Name)

    task.delay(Settings.BlockHold, function()
        if thisToken ~= BlockToken or not AutoBlockOwned then
            return
        end
        AutoBlockOwned = false
        if getCharacter() == character then
            pcall(Block.Unblock)
        end
    end)

    return true
end

local function scheduleParry(attacker, attackKind, remainingSeconds, comboStep, swingKey, pending, replicatedHitbox)
    if not shouldParryAttack(attackKind) or type(remainingSeconds) ~= "number" then
        return
    end
    if not isValidTarget(attacker) then
        return
    end
    -- For long authoritative windups, the player may not be inside the eventual
    -- melee box yet. Queue the signal and validate the geometry again at impact.
    if replicatedHitbox or remainingSeconds <= 0.40 then
        if not isAttackThreatening(attacker, attackKind, remainingSeconds, comboStep, replicatedHitbox) then
            return
        end
    end

    local now = os.clock()
    local delay = math.clamp(remainingSeconds - Settings.ParryLead, 0, 2.0)
    local queuedAt = now
    local retryUntil = queuedAt + delay + Settings.ParryRetryWindow

    local function retry()
        if not shouldParryAttack(attackKind) then
            return
        end
        local activePending = pending
        if activePending and activePending.cancelled then
            activePending = nil
        end
        if not isValidTarget(attacker) then
            return
        end

        local elapsed = os.clock() - queuedAt
        local remainingAtAttempt = math.max(0, remainingSeconds - elapsed)
        if attemptParry(attacker, attackKind, remainingAtAttempt, comboStep, swingKey, activePending, replicatedHitbox) then
            return
        end
        if os.clock() < retryUntil then
            task.delay(Settings.ParryRetryInterval, retry)
        end
    end

    if delay <= 0 then
        retry()
    else
        task.delay(delay, retry)
    end
end

local function dispatchIncomingAttack(attacker, attackKind, remainingSeconds, comboStep, swingKey, replicatedHitbox)
    if attackKind ~= "M1" and attackKind ~= "M2" then
        return false
    end
    if not shouldParryAttack(attackKind) or not isValidTarget(attacker) then
        return false
    end

    local key = swingKey or makeAttackKey(attacker, attackKind, tostring(math.floor(os.clock() * 1000)))
    if SeenAttackKeys[key] then
        return false
    end
    if type(isAttackThreatening) ~= "function" then
        return false
    end
    if replicatedHitbox or remainingSeconds <= 0.40 then
        if not isAttackThreatening(attacker, attackKind, remainingSeconds, comboStep, replicatedHitbox) then
            return false
        end
    end

    SeenAttackKeys[key] = os.clock()
    LastAttackByAttacker[attacker] = { kind = attackKind, time = os.clock(), key = key }

    local pending
    if canStartCounterForAttack(attackKind) then
        -- M2 styles can produce several hitbox timestamps for one animation.
        -- Share one counter record across those hits, so any successful parry
        -- can confirm the same counter without scheduling several M2 attacks.
        local counterKey = string.gsub(tostring(key), ":hit:%d+$", "")
        pending = PendingCounters[counterKey]
        if not pending then
            pending = {
                id = counterKey,
                key = counterKey,
                attacker = attacker,
                attackKind = attackKind,
                createdAt = os.clock(),
                confirmed = false,
                fired = false,
                cancelled = false,
                expiryToken = 0,
            }
            PendingCounters[counterKey] = pending
        end
        pending.expiryToken = pending.expiryToken + 1
        local expiryToken = pending.expiryToken
        local expiryDelay = math.max(0, remainingSeconds) + 1.0
        task.delay(expiryDelay, function()
            if pending.expiryToken == expiryToken and not pending.confirmed and not pending.fired then
                pending.cancelled = true
                if PendingCounters[counterKey] == pending then
                    PendingCounters[counterKey] = nil
                end
            end
        end)
    end

    scheduleParry(attacker, attackKind, remainingSeconds, comboStep, key, pending, replicatedHitbox)
    return true
end

local function handleM1Track(character, track)
    if not (Settings.Enabled or Settings.CounterEnabled) or not track or SeenTracks[track] then
        return
    end
    local animation
    local ok = pcall(function()
        animation = track.Animation
    end)
    if not ok or not animation then
        return
    end
    local comboStep = getM1AnimationStep(character, animation)
    if not comboStep then
        return
    end
    if WatchingTracks[track] then
        return
    end

    WatchingTracks[track] = true
    task.spawn(function()
        local deadline = os.clock() + 1.25
        while track and track.IsPlaying and os.clock() < deadline do
            if LastM1Authoritative[character] and os.clock() - LastM1Authoritative[character] < 1.00 then
                WatchingTracks[track] = nil
                SeenTracks[track] = true
                return
            end

            local remaining = getM1RemainingDelay(character, track, comboStep)
            if remaining <= 0.42 and isAttackThreatening(character, "M1", remaining, comboStep) then
                local key = makeAttackKey(character, "M1", getTrackSequenceKey(track))
                if dispatchIncomingAttack(character, "M1", remaining, comboStep, key) then
                    WatchingTracks[track] = nil
                    SeenTracks[track] = true
                    return
                end
            end
            task.wait(0.025)
        end
        WatchingTracks[track] = nil
    end)
end

local function handleM2Track(character, track)
    if not (Settings.Enabled or Settings.CounterEnabled) or not track or SeenTracks[track] then
        return
    end
    if not isM2Track(character, track) then
        return
    end
    if WatchingTracks[track] then
        return
    end

    WatchingTracks[track] = true
    task.spawn(function()
        local deadline = os.clock() + 1.65
        while track and track.IsPlaying and os.clock() < deadline do
            local remainingDelays = getM2RemainingDelays(character, track)
            if #remainingDelays > 0 then
                local firstThreatIndex
                for index, hit in ipairs(remainingDelays) do
                    if hit.seconds <= 0.50 and isAttackThreatening(character, "M2", hit.seconds, nil) then
                        firstThreatIndex = index
                        break
                    end
                end

                if firstThreatIndex then
                    local key = makeAttackKey(character, "M2", getTrackSequenceKey(track))
                    local acceptedAny = false
                    for index = firstThreatIndex, #remainingDelays do
                        local hit = remainingDelays[index]
                        local swingKey = key .. ":hit:" .. tostring(hit.index)
                        if dispatchIncomingAttack(character, "M2", hit.seconds, nil, swingKey) then
                            acceptedAny = true
                        end
                    end
                    if acceptedAny then
                        WatchingTracks[track] = nil
                        SeenTracks[track] = true
                        return
                    end
                end
            end
            task.wait(0.025)
        end
        WatchingTracks[track] = nil
    end)
end

local function scanActiveAttackTracks(character)
    if not (Settings.Enabled or Settings.CounterEnabled) or not isValidTarget(character) then
        return
    end
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local animator = humanoid and humanoid:FindFirstChildOfClass("Animator")
    if not animator then
        return
    end
    for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
        handleM1Track(character, track)
        handleM2Track(character, track)
    end
end

local function attachCharacter(player, character)
    if not character or player == LocalPlayer or AttachedCharacters[character] then
        return
    end
    AttachedCharacters[character] = true

    for _, attributeName in ipairs({ "M1", "M2", "CombatAttacking" }) do
        local wasActive = character:GetAttribute(attributeName) == true
        keepCharacterConnection(character, character:GetAttributeChangedSignal(attributeName):Connect(function()
            local isActive = character:GetAttribute(attributeName) == true
            if isActive and not wasActive then
                scanActiveAttackTracks(character)
            end
            wasActive = isActive
        end))
        if wasActive then
            scanActiveAttackTracks(character)
        end
    end

    task.spawn(function()
        local humanoid = character:FindFirstChildOfClass("Humanoid") or character:WaitForChild("Humanoid", 10)
        if not humanoid or not character.Parent or player.Character ~= character then
            return
        end

        local function connectAnimator(animator)
            if not animator or not animator:IsA("Animator") then
                return
            end
            keepCharacterConnection(character, animator.AnimationPlayed:Connect(function(track)
                handleM1Track(character, track)
                handleM2Track(character, track)
            end))
            for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
                handleM1Track(character, track)
                handleM2Track(character, track)
            end
        end

        local animator = humanoid:FindFirstChildOfClass("Animator")
        if animator then
            connectAnimator(animator)
        else
            keepCharacterConnection(character, humanoid.ChildAdded:Connect(function(child)
                if child:IsA("Animator") then
                    connectAnimator(child)
                end
            end))
        end
    end)
end

local function attachPlayer(player)
    if player == LocalPlayer then
        return
    end
    if player.Character then
        attachCharacter(player, player.Character)
    end
    keepConnection(player.CharacterAdded:Connect(function(character)
        attachCharacter(player, character)
    end))
end

-- Primary M1 signal. CombatBroadcast sends (eventName, attacker, animationId,
-- serverStartTime, serverHitTime, ...), as confirmed in CombatBroadcast and
-- CombatReplicatorClient from the provided dump.
local function connectM1Windup()
    local network = requirePath(ReplicatedStorage, { "Shared", "Network" }, 15)
    local remote = network and network:WaitForChild("CombatBroadcastURE", 15)
    if not remote or not remote:IsA("UnreliableRemoteEvent") then
        warn("[ALEMANHA HUB] CombatBroadcastURE unavailable; M1 animation fallback remains active.")
        return
    end

    keepConnection(remote.OnClientEvent:Connect(function(eventName, attacker, animationId, serverStartTime, serverHitTime)
        if eventName ~= "M1Windup" or not (Settings.Enabled or Settings.CounterEnabled) then
            return
        end
        if typeof(attacker) ~= "Instance" or not attacker:IsA("Model") then
            return
        end
        if type(serverHitTime) ~= "number" or not isValidTarget(attacker) then
            return
        end

        local remaining = serverHitTime - Workspace:GetServerTimeNow()
        if remaining < -0.20 or remaining > 1.75 then
            return
        end

        local comboStep = getM1StepFromAnimationId(attacker, animationId)
        local startKey = type(serverStartTime) == "number" and string.format("%.3f", serverStartTime) or tostring(animationId)
        local key = makeAttackKey(attacker, "M1", "server:" .. tostring(animationId) .. ":" .. startKey)
        if dispatchIncomingAttack(attacker, "M1", math.max(0, remaining), comboStep, key) then
            LastM1Authoritative[attacker] = os.clock()
        end
    end))
    log("M1Windup listener active.")
end

local function connectReplicatedHitboxes()
    local folder = Workspace:WaitForChild("Hitboxes", 15)
    if not folder then
        warn("[ALEMANHA HUB] workspace.Hitboxes unavailable; animation/event prediction remains active.")
        return
    end

    local accumulator = 0
    keepConnection(RunService.Heartbeat:Connect(function(deltaTime)
        if not (Settings.Enabled or Settings.CounterEnabled) then
            return
        end
        accumulator = accumulator + deltaTime
        if accumulator < Settings.HitboxScanInterval then
            return
        end
        accumulator = 0
        pruneAttackCaches()

        for _, hitboxPart in ipairs(folder:GetChildren()) do
            if hitboxPart:IsA("BasePart") then
                local ownerName = hitboxPart:GetAttribute("Owner")
                local attackName = hitboxPart:GetAttribute("AttackName")
                local swingId = hitboxPart:GetAttribute("VictimSwingId")
                if type(ownerName) == "string"
                    and (attackName == "M1" or attackName == "M2")
                    and type(swingId) == "string"
                    and swingId ~= "" then
                    local swingKey = ownerName .. "\001" .. attackName .. "\001" .. swingId
                    if not SeenHitboxSwings[swingKey] then
                        local attacker = findAttackerByCharacterName(ownerName)
                        if attacker and isValidTarget(attacker) and isReplicatedHitboxThreatening(attacker, hitboxPart) then
                            local lastAttack = LastAttackByAttacker[attacker]
                            if not lastAttack or lastAttack.kind ~= attackName or os.clock() - lastAttack.time > 0.55 then
                                local fullKey = makeAttackKey(attacker, attackName, "hitbox:" .. swingId)
                                dispatchIncomingAttack(attacker, attackName, 0.04, nil, fullKey, hitboxPart)
                            end
                            SeenHitboxSwings[swingKey] = os.clock()
                        end
                    end
                end
            end
        end
    end))

    log("Replicated hitbox fallback active (Owner / AttackName / VictimSwingId).")
end

local function initializeCombatListeners()
    watchLocalCharacter(getCharacter())
    keepConnection(LocalPlayer.CharacterAdded:Connect(function(character)
        task.defer(function()
            watchLocalCharacter(character)
        end)
    end))

    for _, player in ipairs(Players:GetPlayers()) do
        attachPlayer(player)
    end
    keepConnection(Players.PlayerAdded:Connect(attachPlayer))
    keepConnection(Players.PlayerRemoving:Connect(function(player)
        if player.Character then
            local list = CharacterConnections[player.Character]
            if list then
                for _, connection in ipairs(list) do
                    safeDisconnect(connection)
                end
                CharacterConnections[player.Character] = nil
            end
        end
    end))

    connectM1Windup()
    connectReplicatedHitboxes()
    log("Combat engine initialized using the supplied Gakuran dump.")
end

initializeCombatListeners()

-- ALEMANHA HUB 1.0 | Combat-only interface
-- UI rebuilt to match the supplied dark/gold/red reference.
-- Combat logic above this section is intentionally preserved.

local GUI_NAME = "ALEMANHA_HUB_GUI"
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = GUI_NAME
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 9999

local guiParent
if type(gethui) == "function" then
    local ok, hiddenGui = pcall(gethui)
    if ok and hiddenGui then
        guiParent = hiddenGui
    end
end

guiParent = guiParent or CoreGui
local parentOK = pcall(function()
    ScreenGui.Parent = guiParent
end)
if not parentOK then
    ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local function addCorner(parent, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius)
    corner.Parent = parent
    return corner
end

local function addStroke(parent, color, thickness, transparency)
    local stroke = Instance.new("UIStroke")
    stroke.Color = color
    stroke.Thickness = thickness or 1
    stroke.Transparency = transparency or 0
    stroke.Parent = parent
    return stroke
end

local function addText(parent, name, text, position, size, font, color, textSize, xAlign)
    local label = Instance.new("TextLabel")
    label.Name = name
    label.BackgroundTransparency = 1
    label.Position = position
    label.Size = size
    label.Font = font or Enum.Font.Gotham
    label.Text = text
    label.TextColor3 = color or Color3.fromRGB(235, 235, 235)
    label.TextSize = textSize or 14
    label.TextXAlignment = xAlign or Enum.TextXAlignment.Left
    label.TextYAlignment = Enum.TextYAlignment.Center
    label.Parent = parent
    return label
end

local function addGermanFlag(parent, name, position, size, radius)
    local flag = Instance.new("Frame")
    flag.Name = name
    flag.Position = position
    flag.Size = size
    flag.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    flag.BorderSizePixel = 0
    flag.ClipsDescendants = true
    flag.ZIndex = (parent.ZIndex or 1) + 1
    flag.Parent = parent
    addCorner(flag, radius or 3)

    local stripeHeight = 1 / 3
    local stripes = {
        { "Black", Color3.fromRGB(0, 0, 0), 0 },
        { "Red", Color3.fromRGB(190, 0, 0), stripeHeight },
        { "Gold", Color3.fromRGB(255, 190, 0), stripeHeight * 2 },
    }

    for _, item in ipairs(stripes) do
        local stripe = Instance.new("Frame")
        stripe.Name = item[1]
        stripe.Position = UDim2.new(0, 0, item[3], 0)
        stripe.Size = UDim2.new(1, 0, stripeHeight, 1)
        stripe.BackgroundColor3 = item[2]
        stripe.BorderSizePixel = 0
        stripe.ZIndex = flag.ZIndex + 1
        stripe.Parent = flag
    end
    return flag
end

local function getViewport()
    local camera = Workspace.CurrentCamera
    return camera and camera.ViewportSize or Vector2.new(1280, 720)
end

-- Main window: scales down on smaller displays while keeping the same layout.
local Main = Instance.new("Frame")
Main.Name = "Main"
Main.AnchorPoint = Vector2.new(0.5, 0.5)
Main.Position = UDim2.fromScale(0.5, 0.5)
Main.Size = UDim2.fromOffset(900, 635)
Main.BackgroundColor3 = Color3.fromRGB(7, 7, 8)
Main.BorderSizePixel = 0
Main.ClipsDescendants = true
Main.Parent = ScreenGui
addCorner(Main, 18)
addStroke(Main, Color3.fromRGB(43, 43, 43), 1.5, 0.05)

local MainGradient = Instance.new("UIGradient")
MainGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(12, 12, 13)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(5, 5, 6)),
})
MainGradient.Rotation = 90
MainGradient.Parent = Main

local MainScale = Instance.new("UIScale")
MainScale.Name = "ResponsiveScale"
MainScale.Parent = Main

local function updateResponsiveScale()
    local viewport = getViewport()
    -- Keep every control/layout dimension intact, but scale the whole panel
    -- down by 10% on normal displays. Smaller viewports still get responsive fit.
    local scale = math.min(0.90, (viewport.X - 20) / 900, (viewport.Y - 20) / 635)
    MainScale.Scale = math.clamp(scale, 0.30, 0.90)
end
updateResponsiveScale()

local cameraForScale = Workspace.CurrentCamera
if cameraForScale then
    keepConnection(cameraForScale:GetPropertyChangedSignal("ViewportSize"):Connect(updateResponsiveScale))
end

-- Header -----------------------------------------------------------------------
local Header = Instance.new("Frame")
Header.Name = "Header"
Header.Position = UDim2.fromOffset(0, 0)
Header.Size = UDim2.new(1, 0, 0, 100)
Header.BackgroundColor3 = Color3.fromRGB(8, 8, 9)
Header.BorderSizePixel = 0
Header.Parent = Main

local HeaderBottom = Instance.new("Frame")
HeaderBottom.Name = "HeaderBottomLine"
HeaderBottom.Position = UDim2.new(0, 0, 1, -1)
HeaderBottom.Size = UDim2.new(1, 0, 0, 1)
HeaderBottom.BackgroundColor3 = Color3.fromRGB(39, 39, 40)
HeaderBottom.BorderSizePixel = 0
HeaderBottom.Parent = Header

-- This transparent region is the only draggable part of the header.
local HeaderDragArea = Instance.new("Frame")
HeaderDragArea.Name = "HeaderDragArea"
HeaderDragArea.Position = UDim2.fromOffset(20, 8)
HeaderDragArea.Size = UDim2.new(1, -150, 1, -16)
HeaderDragArea.BackgroundTransparency = 1
HeaderDragArea.Active = true
HeaderDragArea.Parent = Header

local HeaderTitle = Instance.new("TextLabel")
HeaderTitle.Name = "HubTitle"
HeaderTitle.Position = UDim2.fromOffset(0, 8)
HeaderTitle.Size = UDim2.new(1, 0, 0, 45)
HeaderTitle.BackgroundTransparency = 1
HeaderTitle.Font = Enum.Font.GothamBold
HeaderTitle.RichText = true
HeaderTitle.Text = '<font color="#F0F0F0">ALEMANHA </font><font color="#B51D27">HUB</font><font color="#E2B93B"> 1.0</font>'
HeaderTitle.TextColor3 = Color3.fromRGB(240, 240, 240)
HeaderTitle.TextSize = 34
HeaderTitle.TextXAlignment = Enum.TextXAlignment.Left
HeaderTitle.Parent = HeaderDragArea

addText(
    HeaderDragArea,
    "Subtitle",
    "Gakuran  |  By unlockedz",
    UDim2.fromOffset(1, 53),
    UDim2.new(1, 0, 0, 25),
    Enum.Font.GothamMedium,
    Color3.fromRGB(175, 175, 175),
    17,
    Enum.TextXAlignment.Left
)

local function createHeaderButton(name, text, xOffset, textColor)
    local button = Instance.new("TextButton")
    button.Name = name
    button.AnchorPoint = Vector2.new(1, 0)
    button.Position = UDim2.new(1, xOffset, 0, 17)
    button.Size = UDim2.fromOffset(38, 38)
    button.BackgroundColor3 = Color3.fromRGB(18, 18, 20)
    button.BorderSizePixel = 0
    button.AutoButtonColor = true
    button.Font = Enum.Font.GothamMedium
    button.Text = text
    button.TextColor3 = textColor
    button.TextSize = 21
    button.Parent = Header
    addCorner(button, 10)
    addStroke(button, Color3.fromRGB(45, 45, 47), 1, 0.15)
    return button
end

local CloseButton = createHeaderButton("CloseButton", "×", -18, Color3.fromRGB(195, 45, 48))
local MinimizeButton = createHeaderButton("MinimizeButton", "—", -64, Color3.fromRGB(225, 190, 55))

-- Left sidebar: Combat is the only category. -----------------------------------
local Sidebar = Instance.new("Frame")
Sidebar.Name = "Sidebar"
Sidebar.Position = UDim2.fromOffset(0, 100)
Sidebar.Size = UDim2.new(0, 205, 1, -150)
Sidebar.BackgroundColor3 = Color3.fromRGB(8, 8, 9)
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main

local SidebarDivider = Instance.new("Frame")
SidebarDivider.Name = "SidebarDivider"
SidebarDivider.Position = UDim2.new(1, -1, 0, 0)
SidebarDivider.Size = UDim2.new(0, 1, 1, 0)
SidebarDivider.BackgroundColor3 = Color3.fromRGB(42, 42, 43)
SidebarDivider.BorderSizePixel = 0
SidebarDivider.Parent = Sidebar

local CombatNav = Instance.new("Frame")
CombatNav.Name = "CombatNavigationItem"
CombatNav.Position = UDim2.fromOffset(14, 24)
CombatNav.Size = UDim2.new(1, -28, 0, 60)
CombatNav.BackgroundColor3 = Color3.fromRGB(18, 18, 19)
CombatNav.BorderSizePixel = 0
CombatNav.Parent = Sidebar
addCorner(CombatNav, 8)

local NavAccent = Instance.new("Frame")
NavAccent.Name = "SelectedAccent"
NavAccent.Size = UDim2.new(0, 5, 1, -8)
NavAccent.Position = UDim2.fromOffset(0, 4)
NavAccent.BackgroundColor3 = Color3.fromRGB(222, 185, 45)
NavAccent.BorderSizePixel = 0
NavAccent.Parent = CombatNav
addCorner(NavAccent, 3)

local NavIcon = Instance.new("Frame")
NavIcon.Name = "CombatIcon"
NavIcon.Position = UDim2.fromOffset(22, 15)
NavIcon.Size = UDim2.fromOffset(30, 30)
NavIcon.BackgroundColor3 = Color3.fromRGB(54, 18, 20)
NavIcon.BorderSizePixel = 0
NavIcon.Parent = CombatNav
addCorner(NavIcon, 8)
addText(NavIcon, "IconLetter", "C", UDim2.fromScale(0, 0), UDim2.fromScale(1, 1), Enum.Font.GothamBold, Color3.fromRGB(229, 190, 53), 17, Enum.TextXAlignment.Center)
addText(CombatNav, "CombatNavText", "COMBAT", UDim2.fromOffset(64, 0), UDim2.new(1, -72, 1, 0), Enum.Font.GothamBold, Color3.fromRGB(225, 190, 58), 17)

local CombatNavButton = Instance.new("TextButton")
CombatNavButton.Name = "CombatNavButton"
CombatNavButton.Size = UDim2.fromScale(1, 1)
CombatNavButton.BackgroundTransparency = 1
CombatNavButton.Text = ""
CombatNavButton.AutoButtonColor = false
CombatNavButton.ZIndex = 10
CombatNavButton.Parent = CombatNav

local CounterNav = Instance.new("Frame")
CounterNav.Name = "CounterNavigationItem"
CounterNav.Position = UDim2.fromOffset(14, 96)
CounterNav.Size = UDim2.new(1, -28, 0, 60)
CounterNav.BackgroundColor3 = Color3.fromRGB(8, 8, 9)
CounterNav.BorderSizePixel = 0
CounterNav.Parent = Sidebar
addCorner(CounterNav, 8)

local CounterNavAccent = Instance.new("Frame")
CounterNavAccent.Name = "SelectedAccent"
CounterNavAccent.Size = UDim2.new(0, 5, 1, -8)
CounterNavAccent.Position = UDim2.fromOffset(0, 4)
CounterNavAccent.BackgroundColor3 = Color3.fromRGB(190, 35, 40)
CounterNavAccent.BorderSizePixel = 0
CounterNavAccent.Visible = false
CounterNavAccent.Parent = CounterNav
addCorner(CounterNavAccent, 3)

local CounterIcon = Instance.new("Frame")
CounterIcon.Name = "CounterIcon"
CounterIcon.Position = UDim2.fromOffset(22, 15)
CounterIcon.Size = UDim2.fromOffset(30, 30)
CounterIcon.BackgroundColor3 = Color3.fromRGB(25, 18, 19)
CounterIcon.BorderSizePixel = 0
CounterIcon.Parent = CounterNav
addCorner(CounterIcon, 8)
addText(CounterIcon, "IconLetter", "M2", UDim2.fromScale(0, 0), UDim2.fromScale(1, 1), Enum.Font.GothamBold, Color3.fromRGB(188, 65, 70), 12, Enum.TextXAlignment.Center)
addText(CounterNav, "CounterNavText", "COUNTER", UDim2.fromOffset(64, 0), UDim2.new(1, -72, 1, 0), Enum.Font.GothamBold, Color3.fromRGB(165, 165, 169), 16)

local CounterNavButton = Instance.new("TextButton")
CounterNavButton.Name = "CounterNavButton"
CounterNavButton.Size = UDim2.fromScale(1, 1)
CounterNavButton.BackgroundTransparency = 1
CounterNavButton.Text = ""
CounterNavButton.AutoButtonColor = false
CounterNavButton.ZIndex = 10
CounterNavButton.Parent = CounterNav

-- German flag banner and the requested status block.
local FlagBanner = Instance.new("Frame")
FlagBanner.Name = "GermanFlagBanner"
FlagBanner.Position = UDim2.new(0, 12, 1, -178)
FlagBanner.Size = UDim2.new(1, -24, 0, 82)
FlagBanner.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
FlagBanner.BorderSizePixel = 0
FlagBanner.ClipsDescendants = true
FlagBanner.Parent = Sidebar
addCorner(FlagBanner, 5)

local flagBlack = Instance.new("Frame")
flagBlack.Size = UDim2.new(1, 0, 1 / 3, 1)
flagBlack.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
flagBlack.BorderSizePixel = 0
flagBlack.Parent = FlagBanner
local flagRed = Instance.new("Frame")
flagRed.Position = UDim2.new(0, 0, 1 / 3, 0)
flagRed.Size = UDim2.new(1, 0, 1 / 3, 1)
flagRed.BackgroundColor3 = Color3.fromRGB(190, 0, 0)
flagRed.BorderSizePixel = 0
flagRed.Parent = FlagBanner
local flagGold = Instance.new("Frame")
flagGold.Position = UDim2.new(0, 0, 2 / 3, 0)
flagGold.Size = UDim2.new(1, 0, 1 / 3, 1)
flagGold.BackgroundColor3 = Color3.fromRGB(255, 190, 0)
flagGold.BorderSizePixel = 0
flagGold.Parent = FlagBanner

local Crest = Instance.new("Frame")
Crest.Name = "GermanCrest"
Crest.AnchorPoint = Vector2.new(0.5, 0.5)
Crest.Position = UDim2.fromScale(0.5, 0.5)
Crest.Size = UDim2.fromOffset(54, 66)
Crest.BackgroundColor3 = Color3.fromRGB(17, 17, 17)
Crest.BorderSizePixel = 0
Crest.ZIndex = 3
Crest.Parent = FlagBanner
addCorner(Crest, 8)
addStroke(Crest, Color3.fromRGB(226, 190, 53), 2, 0)
local CrestText = addText(Crest, "CrestText", "DE", UDim2.fromScale(0, 0), UDim2.fromScale(1, 1), Enum.Font.GothamBlack, Color3.fromRGB(235, 196, 58), 22, Enum.TextXAlignment.Center)
CrestText.ZIndex = 4

local StatusText = Instance.new("TextLabel")
StatusText.Name = "StatusText"
StatusText.Position = UDim2.new(0, 18, 1, -87)
StatusText.Size = UDim2.new(1, -34, 0, 22)
StatusText.BackgroundTransparency = 1
StatusText.RichText = true
StatusText.Font = Enum.Font.Gotham
StatusText.Text = 'Status: <font color="#43B66B">Injetado</font>'
StatusText.TextColor3 = Color3.fromRGB(220, 220, 220)
StatusText.TextSize = 14
StatusText.TextXAlignment = Enum.TextXAlignment.Left
StatusText.Parent = Sidebar

addText(Sidebar, "GameText", "Game: Gakuran", UDim2.new(0, 18, 1, -62), UDim2.new(1, -34, 0, 22), Enum.Font.Gotham, Color3.fromRGB(220, 220, 220), 14)
addText(Sidebar, "VersionText", "Version: 1.0", UDim2.new(0, 18, 1, -38), UDim2.new(1, -34, 0, 22), Enum.Font.Gotham, Color3.fromRGB(220, 220, 220), 14)

-- Main content: Combat opens immediately and contains only the three existing settings.
local Content = Instance.new("Frame")
Content.Name = "CombatContent"
Content.Position = UDim2.fromOffset(205, 100)
Content.Size = UDim2.new(1, -205, 1, -150)
Content.BackgroundTransparency = 1
Content.Parent = Main

local ContentInset = Instance.new("Frame")
ContentInset.Name = "ContentInset"
ContentInset.Position = UDim2.fromOffset(35, 18)
ContentInset.Size = UDim2.new(1, -70, 1, -35)
ContentInset.BackgroundTransparency = 1
ContentInset.Parent = Content

addText(ContentInset, "PageTitle", "COMBAT", UDim2.fromOffset(0, 0), UDim2.new(1, 0, 0, 48), Enum.Font.GothamBold, Color3.fromRGB(225, 190, 52), 30)

local TitleUnderline = Instance.new("Frame")
TitleUnderline.Name = "TitleUnderline"
TitleUnderline.Position = UDim2.fromOffset(0, 58)
TitleUnderline.Size = UDim2.new(1, 0, 0, 4)
TitleUnderline.BackgroundColor3 = Color3.fromRGB(153, 24, 29)
TitleUnderline.BorderSizePixel = 0
TitleUnderline.Parent = ContentInset
local UnderlineGradient = Instance.new("UIGradient")
UnderlineGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(165, 28, 34)),
    ColorSequenceKeypoint.new(0.52, Color3.fromRGB(203, 159, 44)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(231, 196, 62)),
})
UnderlineGradient.Parent = TitleUnderline

addText(ContentInset, "CombatSectionLabel", "COMBAT", UDim2.fromOffset(0, 78), UDim2.new(1, 0, 0, 35), Enum.Font.GothamBold, Color3.fromRGB(172, 42, 47), 19)

local function createSettingCard(name, title, description, y, pageParent)
    local card = Instance.new("Frame")
    card.Name = name
    card.Position = UDim2.fromOffset(0, y)
    card.Size = UDim2.new(1, 0, 0, 82)
    card.BackgroundColor3 = Color3.fromRGB(19, 19, 21)
    card.BorderSizePixel = 0
    card.Parent = pageParent or ContentInset
    addCorner(card, 10)
    addStroke(card, Color3.fromRGB(42, 42, 44), 1, 0.25)

    addText(card, "Title", title, UDim2.fromOffset(20, 12), UDim2.new(1, -210, 0, 28), Enum.Font.GothamBold, Color3.fromRGB(238, 238, 238), 17)
    addText(card, "Description", description, UDim2.fromOffset(20, 42), UDim2.new(1, -210, 0, 25), Enum.Font.Gotham, Color3.fromRGB(158, 158, 162), 13)
    return card
end

-- Auto Parry toggle row --------------------------------------------------------
local AutoParryCard = createSettingCard(
    "AutoParryCard",
    "Auto Parry",
    "Automatically parry incoming attacks",
    125
)

local Toggle = Instance.new("TextButton")
Toggle.Name = "AutoParryToggle"
Toggle.AnchorPoint = Vector2.new(1, 0.5)
Toggle.Position = UDim2.new(1, -18, 0.5, 0)
Toggle.Size = UDim2.fromOffset(104, 42)
Toggle.BackgroundColor3 = Color3.fromRGB(40, 40, 42)
Toggle.BorderSizePixel = 0
Toggle.AutoButtonColor = false
Toggle.Text = ""
Toggle.Parent = AutoParryCard
addCorner(Toggle, 21)
addStroke(Toggle, Color3.fromRGB(65, 65, 67), 1, 0.2)

local ToggleText = addText(Toggle, "ToggleText", "OFF", UDim2.fromOffset(42, 0), UDim2.fromOffset(46, 42), Enum.Font.GothamBold, Color3.fromRGB(220, 220, 220), 13, Enum.TextXAlignment.Center)
local ToggleKnob = Instance.new("Frame")
ToggleKnob.Name = "ToggleKnob"
ToggleKnob.Position = UDim2.fromOffset(6, 6)
ToggleKnob.Size = UDim2.fromOffset(30, 30)
ToggleKnob.BackgroundColor3 = Color3.fromRGB(245, 245, 245)
ToggleKnob.BorderSizePixel = 0
ToggleKnob.Parent = Toggle
addCorner(ToggleKnob, 15)

-- Reusable compact selector card. ------------------------------------------------
local function createSelectorCard(name, title, description, y, displayText)
    local card = createSettingCard(name, title, description, y)

    local controls = Instance.new("Frame")
    controls.Name = "ValueControls"
    controls.AnchorPoint = Vector2.new(1, 0.5)
    controls.Position = UDim2.new(1, -18, 0.5, 0)
    controls.Size = UDim2.fromOffset(174, 42)
    controls.BackgroundTransparency = 1
    controls.Parent = card

    local function makeStepButton(buttonName, buttonText, x)
        local button = Instance.new("TextButton")
        button.Name = buttonName
        button.Position = UDim2.fromOffset(x, 5)
        button.Size = UDim2.fromOffset(32, 32)
        button.BackgroundColor3 = Color3.fromRGB(37, 37, 40)
        button.BorderSizePixel = 0
        button.AutoButtonColor = true
        button.Font = Enum.Font.GothamBold
        button.Text = buttonText
        button.TextColor3 = Color3.fromRGB(235, 235, 235)
        button.TextSize = 18
        button.Parent = controls
        addCorner(button, 7)
        return button
    end

    local minus = makeStepButton("Decrease", "−", 0)
    local value = Instance.new("TextLabel")
    value.Name = "Value"
    value.Position = UDim2.fromOffset(38, 5)
    value.Size = UDim2.fromOffset(98, 32)
    value.BackgroundColor3 = Color3.fromRGB(12, 12, 14)
    value.BorderSizePixel = 0
    value.Font = Enum.Font.GothamMedium
    value.Text = displayText
    value.TextColor3 = Color3.fromRGB(221, 221, 221)
    value.TextSize = 13
    value.Parent = controls
    addCorner(value, 7)

    local plus = makeStepButton("Increase", "+", 142)
    return card, minus, plus, value
end

local RotationCard, rotationMinus, rotationPlus, rotationValue = createSelectorCard(
    "ParryRotationCard",
    "Parry Rotation",
    "Choose the angle from which attacks can be parried",
    220,
    tostring(Settings.ParryRotation) .. "°"
)

local DistanceCard, distanceMinus, distancePlus, distanceValue = createSelectorCard(
    "ParryDistanceCard",
    "Parry Distance",
    "Set how far away incoming attacks are detected",
    315,
    tostring(Settings.ParryDistance) .. " studs"
)

local rotationOptions = { 90, 180, 360 }
local updateFooter

local function changeRotation(step)
    local currentIndex = 1
    for index, option in ipairs(rotationOptions) do
        if option == Settings.ParryRotation then
            currentIndex = index
            break
        end
    end

    local nextIndex = ((currentIndex - 1 + step) % #rotationOptions) + 1
    Settings.ParryRotation = rotationOptions[nextIndex]
    rotationValue.Text = tostring(Settings.ParryRotation) .. "°"
    updateFooter()
    log("Parry Rotation:", Settings.ParryRotation)
end

local function changeDistance(step)
    Settings.ParryDistance = math.clamp(Settings.ParryDistance + step, 1, 15)
    distanceValue.Text = tostring(Settings.ParryDistance) .. " studs"
    updateFooter()
    log("Parry Distance:", Settings.ParryDistance)
end

keepConnection(rotationMinus.Activated:Connect(function() changeRotation(-1) end))
keepConnection(rotationPlus.Activated:Connect(function() changeRotation(1) end))
keepConnection(distanceMinus.Activated:Connect(function() changeDistance(-1) end))
keepConnection(distancePlus.Activated:Connect(function() changeDistance(1) end))

-- Counter page ------------------------------------------------------------------
local CounterContent = Instance.new("Frame")
CounterContent.Name = "CounterContent"
CounterContent.Position = UDim2.fromOffset(205, 100)
CounterContent.Size = UDim2.new(1, -205, 1, -150)
CounterContent.BackgroundTransparency = 1
CounterContent.Visible = false
CounterContent.Parent = Main

local CounterInset = Instance.new("Frame")
CounterInset.Name = "CounterInset"
CounterInset.Position = UDim2.fromOffset(35, 18)
CounterInset.Size = UDim2.new(1, -70, 1, -35)
CounterInset.BackgroundTransparency = 1
CounterInset.Parent = CounterContent

addText(CounterInset, "PageTitle", "COUNTER", UDim2.fromOffset(0, 0), UDim2.new(1, 0, 0, 48), Enum.Font.GothamBold, Color3.fromRGB(225, 190, 52), 30)

local CounterTitleUnderline = Instance.new("Frame")
CounterTitleUnderline.Name = "TitleUnderline"
CounterTitleUnderline.Position = UDim2.fromOffset(0, 58)
CounterTitleUnderline.Size = UDim2.new(1, 0, 0, 4)
CounterTitleUnderline.BackgroundColor3 = Color3.fromRGB(153, 24, 29)
CounterTitleUnderline.BorderSizePixel = 0
CounterTitleUnderline.Parent = CounterInset

local CounterUnderlineGradient = Instance.new("UIGradient")
CounterUnderlineGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(165, 28, 34)),
    ColorSequenceKeypoint.new(0.52, Color3.fromRGB(203, 159, 44)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(231, 196, 62)),
})
CounterUnderlineGradient.Parent = CounterTitleUnderline

addText(CounterInset, "CounterSectionLabel", "AUTO COUNTER", UDim2.fromOffset(0, 78), UDim2.new(1, 0, 0, 35), Enum.Font.GothamBold, Color3.fromRGB(172, 42, 47), 19)

local AutoCounterCard = createSettingCard(
    "AutoCounterCard",
    "Auto Counter",
    "Automatically use your M2 against the selected enemy attack",
    125,
    CounterInset
)

local CounterToggle = Instance.new("TextButton")
CounterToggle.Name = "AutoCounterToggle"
CounterToggle.AnchorPoint = Vector2.new(1, 0.5)
CounterToggle.Position = UDim2.new(1, -18, 0.5, 0)
CounterToggle.Size = UDim2.fromOffset(104, 42)
CounterToggle.BackgroundColor3 = Color3.fromRGB(38, 38, 40)
CounterToggle.BorderSizePixel = 0
CounterToggle.AutoButtonColor = false
CounterToggle.Text = ""
CounterToggle.Parent = AutoCounterCard
addCorner(CounterToggle, 21)
addStroke(CounterToggle, Color3.fromRGB(65, 65, 67), 1, 0.2)

local CounterToggleText = addText(CounterToggle, "ToggleText", "OFF", UDim2.fromOffset(46, 0), UDim2.fromOffset(46, 42), Enum.Font.GothamBold, Color3.fromRGB(220, 220, 220), 13, Enum.TextXAlignment.Center)
local CounterToggleKnob = Instance.new("Frame")
CounterToggleKnob.Name = "ToggleKnob"
CounterToggleKnob.Position = UDim2.fromOffset(6, 6)
CounterToggleKnob.Size = UDim2.fromOffset(30, 30)
CounterToggleKnob.BackgroundColor3 = Color3.fromRGB(245, 245, 245)
CounterToggleKnob.BorderSizePixel = 0
CounterToggleKnob.Parent = CounterToggle
addCorner(CounterToggleKnob, 15)

local CounterTriggerCard = createSettingCard(
    "CounterTriggerCard",
    "Counter Trigger",
    "Choose which enemy attack activates your M2",
    220,
    CounterInset
)

local CounterModeControls = Instance.new("Frame")
CounterModeControls.Name = "CounterModeControls"
CounterModeControls.AnchorPoint = Vector2.new(1, 0.5)
CounterModeControls.Position = UDim2.new(1, -18, 0.5, 0)
CounterModeControls.Size = UDim2.fromOffset(154, 42)
CounterModeControls.BackgroundTransparency = 1
CounterModeControls.Parent = CounterTriggerCard

local function createCounterModeButton(name, text, x)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Position = UDim2.fromOffset(x, 5)
    button.Size = UDim2.fromOffset(73, 32)
    button.BackgroundColor3 = Color3.fromRGB(37, 37, 40)
    button.BorderSizePixel = 0
    button.AutoButtonColor = true
    button.Font = Enum.Font.GothamBold
    button.Text = text
    button.TextColor3 = Color3.fromRGB(220, 220, 220)
    button.TextSize = 13
    button.Parent = CounterModeControls
    addCorner(button, 7)
    return button
end

local CounterM1Button = createCounterModeButton("CounterM1Button", "M1", 0)
local CounterM2Button = createCounterModeButton("CounterM2Button", "M2", 81)

local function updateCounterModeButtons()
    local m1Selected = Settings.CounterTrigger == "M1"
    CounterM1Button.BackgroundColor3 = m1Selected and Color3.fromRGB(160, 27, 34) or Color3.fromRGB(37, 37, 40)
    CounterM2Button.BackgroundColor3 = not m1Selected and Color3.fromRGB(160, 27, 34) or Color3.fromRGB(37, 37, 40)
    CounterM1Button.TextColor3 = m1Selected and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(205, 205, 208)
    CounterM2Button.TextColor3 = not m1Selected and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(205, 205, 208)
end

local function updateCounterToggle()
    if Settings.CounterEnabled then
        CounterToggle.BackgroundColor3 = Color3.fromRGB(178, 27, 34)
        CounterToggleText.Text = "ON"
        CounterToggleText.Position = UDim2.fromOffset(10, 0)
        CounterToggleText.TextColor3 = Color3.fromRGB(255, 255, 255)
        CounterToggleKnob.Position = UDim2.fromOffset(68, 6)
    else
        CounterToggle.BackgroundColor3 = Color3.fromRGB(38, 38, 40)
        CounterToggleText.Text = "OFF"
        CounterToggleText.Position = UDim2.fromOffset(46, 0)
        CounterToggleText.TextColor3 = Color3.fromRGB(215, 215, 215)
        CounterToggleKnob.Position = UDim2.fromOffset(6, 6)
    end
end

local function setCounterEnabled(enabled)
    local nextEnabled = enabled == true
    Settings.CounterEnabled = nextEnabled

    if not nextEnabled then
        for key, pending in pairs(PendingCounters) do
            pending.cancelled = true
            PendingCounters[key] = nil
        end
        if not Settings.Enabled and AutoBlockOwned and type(Block) == "table" then
            AutoBlockOwned = false
            BlockToken = BlockToken + 1
            pcall(Block.Unblock)
        end
    end

    updateCounterToggle()
    log("Auto Counter:", Settings.CounterEnabled and "ON" or "OFF", "| trigger:", Settings.CounterTrigger)
end

local function setCounterTrigger(trigger)
    if trigger ~= "M1" and trigger ~= "M2" then
        return
    end

    if Settings.CounterTrigger ~= trigger then
        for key, pending in pairs(PendingCounters) do
            pending.cancelled = true
            PendingCounters[key] = nil
        end
    end

    Settings.CounterTrigger = trigger
    updateCounterModeButtons()
    log("Auto Counter trigger:", trigger)
end

keepConnection(CounterToggle.Activated:Connect(function()
    setCounterEnabled(not Settings.CounterEnabled)
end))
keepConnection(CounterM1Button.Activated:Connect(function()
    setCounterTrigger("M1")
end))
keepConnection(CounterM2Button.Activated:Connect(function()
    setCounterTrigger("M2")
end))

updateCounterToggle()
updateCounterModeButtons()

local function setPage(page)
    local showCombat = page == "Combat"
    Content.Visible = showCombat
    CounterContent.Visible = not showCombat

    CombatNav.BackgroundColor3 = showCombat and Color3.fromRGB(18, 18, 19) or Color3.fromRGB(8, 8, 9)
    NavAccent.Visible = showCombat
    NavIcon.BackgroundColor3 = showCombat and Color3.fromRGB(54, 18, 20) or Color3.fromRGB(20, 20, 21)
    local combatLabel = CombatNav:FindFirstChild("CombatNavText")
    if combatLabel then
        combatLabel.TextColor3 = showCombat and Color3.fromRGB(225, 190, 58) or Color3.fromRGB(165, 165, 169)
    end

    CounterNav.BackgroundColor3 = showCombat and Color3.fromRGB(8, 8, 9) or Color3.fromRGB(18, 18, 19)
    CounterNavAccent.Visible = not showCombat
    CounterIcon.BackgroundColor3 = showCombat and Color3.fromRGB(20, 20, 21) or Color3.fromRGB(54, 18, 20)
    local counterLabel = CounterNav:FindFirstChild("CounterNavText")
    if counterLabel then
        counterLabel.TextColor3 = showCombat and Color3.fromRGB(165, 165, 169) or Color3.fromRGB(225, 190, 58)
    end
end

keepConnection(CombatNavButton.Activated:Connect(function()
    setPage("Combat")
end))
keepConnection(CounterNavButton.Activated:Connect(function()
    setPage("Counter")
end))
setPage("Combat")

-- Footer lists only the current combat settings.
local Footer = Instance.new("Frame")
Footer.Name = "Footer"
Footer.Position = UDim2.new(0, 205, 1, -50)
Footer.Size = UDim2.new(1, -205, 0, 42)
Footer.BackgroundColor3 = Color3.fromRGB(8, 8, 9)
Footer.BorderSizePixel = 0
Footer.Parent = Main

local FooterTopLine = Instance.new("Frame")
FooterTopLine.Size = UDim2.new(1, 0, 0, 1)
FooterTopLine.BackgroundColor3 = Color3.fromRGB(42, 42, 43)
FooterTopLine.BorderSizePixel = 0
FooterTopLine.Parent = Footer

local FooterParryText = addText(Footer, "FooterParryText", "Auto Parry: OFF", UDim2.fromOffset(30, 4), UDim2.new(0.34, -30, 1, -7), Enum.Font.GothamMedium, Color3.fromRGB(210, 210, 210), 13)
local FooterRotationText = addText(Footer, "FooterRotationText", "Parry Rotation: 180°", UDim2.new(0.36, 0, 0, 4), UDim2.new(0.32, 0, 1, -7), Enum.Font.GothamMedium, Color3.fromRGB(210, 210, 210), 13, Enum.TextXAlignment.Center)
local FooterDistanceText = addText(Footer, "FooterDistanceText", "Parry Distance: 15 studs", UDim2.new(0.68, 0, 0, 4), UDim2.new(0.30, -20, 1, -7), Enum.Font.GothamMedium, Color3.fromRGB(210, 210, 210), 13, Enum.TextXAlignment.Right)

local BottomFlagAccent = Instance.new("Frame")
BottomFlagAccent.Name = "BottomGermanAccent"
BottomFlagAccent.Position = UDim2.new(0, 0, 1, -7)
BottomFlagAccent.Size = UDim2.new(1, 0, 0, 7)
BottomFlagAccent.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
BottomFlagAccent.BorderSizePixel = 0
BottomFlagAccent.Parent = Main

local BottomRed = Instance.new("Frame")
BottomRed.Position = UDim2.new(0, 0, 0, 2)
BottomRed.Size = UDim2.new(1, 0, 0, 3)
BottomRed.BackgroundColor3 = Color3.fromRGB(190, 0, 0)
BottomRed.BorderSizePixel = 0
BottomRed.Parent = BottomFlagAccent
local BottomGold = Instance.new("Frame")
BottomGold.Position = UDim2.new(0, 0, 0, 5)
BottomGold.Size = UDim2.new(1, 0, 0, 2)
BottomGold.BackgroundColor3 = Color3.fromRGB(255, 190, 0)
BottomGold.BorderSizePixel = 0
BottomGold.Parent = BottomFlagAccent

updateFooter = function()
    FooterParryText.Text = "Auto Parry: " .. (Settings.Enabled and "ON" or "OFF")
    FooterParryText.TextColor3 = Settings.Enabled and Color3.fromRGB(221, 65, 69) or Color3.fromRGB(190, 190, 190)
    FooterRotationText.Text = "Parry Rotation: " .. tostring(Settings.ParryRotation) .. "°"
    FooterDistanceText.Text = "Parry Distance: " .. tostring(Settings.ParryDistance) .. " studs"
end

local function updateToggle()
    if Settings.Enabled then
        Toggle.BackgroundColor3 = Color3.fromRGB(178, 27, 34)
        ToggleText.Text = "ON"
        ToggleText.Position = UDim2.fromOffset(10, 0)
        ToggleText.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleKnob.Position = UDim2.fromOffset(68, 6)
    else
        Toggle.BackgroundColor3 = Color3.fromRGB(38, 38, 40)
        ToggleText.Text = "OFF"
        ToggleText.Position = UDim2.fromOffset(46, 0)
        ToggleText.TextColor3 = Color3.fromRGB(215, 215, 215)
        ToggleKnob.Position = UDim2.fromOffset(6, 6)
    end
    updateFooter()
end

local function setEnabled(enabled)
    Settings.Enabled = enabled == true
    updateToggle()

    if not Settings.Enabled and not Settings.CounterEnabled and AutoBlockOwned and type(Block) == "table" then
        AutoBlockOwned = false
        BlockToken = BlockToken + 1
        pcall(Block.Unblock)
    end

    log("Auto Parry:", Settings.Enabled and "ON" or "OFF")
end

keepConnection(Toggle.Activated:Connect(function()
    setEnabled(not Settings.Enabled)
end))
updateToggle()

-- Draggable header and draggable minimized flag. --------------------------------
local function bindDraggable(handle, target, clampTarget)
    local state = {
        dragging = false,
        dragInput = nil,
        dragStart = nil,
        startPosition = nil,
        moved = false,
    }

    keepConnection(handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            state.dragging = true
            state.moved = false
            state.dragStart = input.Position
            state.startPosition = target.Position
            state.dragInput = nil
        end
    end))

    keepConnection(handle.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            state.dragInput = input
        end
    end))

    keepConnection(UserInputService.InputChanged:Connect(function(input)
        local isMouseMove = input.UserInputType == Enum.UserInputType.MouseMovement
        local isTouchMove = state.dragInput ~= nil and input == state.dragInput

        if state.dragging and (isMouseMove or isTouchMove) then
            local delta = input.Position - state.dragStart
            if delta.Magnitude > 4 then
                state.moved = true
            end

            if state.moved then
                local newPosition = UDim2.new(
                    state.startPosition.X.Scale,
                    state.startPosition.X.Offset + delta.X,
                    state.startPosition.Y.Scale,
                    state.startPosition.Y.Offset + delta.Y
                )

                if clampTarget then
                    local viewport = getViewport()
                    local absSize = target.AbsoluteSize
                    local x = math.clamp(newPosition.X.Offset, 0, math.max(0, viewport.X - absSize.X))
                    local y = math.clamp(newPosition.Y.Offset, 0, math.max(0, viewport.Y - absSize.Y))
                    newPosition = UDim2.fromOffset(x, y)
                end

                target.Position = newPosition
            end
        end
    end))

    keepConnection(UserInputService.InputEnded:Connect(function(input)
        if state.dragging and (
            input.UserInputType == Enum.UserInputType.MouseButton1
            or (input.UserInputType == Enum.UserInputType.Touch and state.dragInput == input)
        ) then
            state.dragging = false
            state.dragInput = nil
            if state.moved then
                task.delay(0.18, function()
                    state.moved = false
                end)
            end
        end
    end))

    return function()
        return state.moved
    end
end

local wasHeaderDragged = bindDraggable(HeaderDragArea, Main, false)

-- Minimized restore button: flag-only square, movable around the screen.
local MinimizedButton = Instance.new("TextButton")
MinimizedButton.Name = "ALEMANHA_HUB_RestoreButton"
MinimizedButton.AnchorPoint = Vector2.new(0, 0)
MinimizedButton.Position = UDim2.fromOffset(24, 180)
MinimizedButton.Size = UDim2.fromOffset(54, 54)
MinimizedButton.BackgroundColor3 = Color3.fromRGB(7, 7, 8)
MinimizedButton.BorderSizePixel = 0
MinimizedButton.AutoButtonColor = false
MinimizedButton.Text = ""
MinimizedButton.Visible = false
MinimizedButton.ZIndex = 30
MinimizedButton.Parent = ScreenGui
addCorner(MinimizedButton, 11)
addStroke(MinimizedButton, Color3.fromRGB(194, 31, 39), 1.5, 0)
addGermanFlag(MinimizedButton, "GermanFlag", UDim2.fromOffset(9, 13), UDim2.fromOffset(36, 28), 3)

local wasIconDragged = bindDraggable(MinimizedButton, MinimizedButton, true)

local function setMinimized(minimized)
    if minimized then
        local panelPosition = Main.AbsolutePosition
        local panelSize = Main.AbsoluteSize
        local iconSize = MinimizedButton.AbsoluteSize

        MinimizedButton.Position = UDim2.fromOffset(
            panelPosition.X + (panelSize.X - iconSize.X) * 0.5,
            panelPosition.Y + (panelSize.Y - iconSize.Y) * 0.5
        )
        Main.Visible = false
        MinimizedButton.Visible = true
        log("Panel minimized.")
    else
        local viewport = getViewport()
        local iconPosition = MinimizedButton.AbsolutePosition
        local iconSize = MinimizedButton.AbsoluteSize
        local panelSize = Main.AbsoluteSize
        local centerX = iconPosition.X + iconSize.X * 0.5
        local centerY = iconPosition.Y + iconSize.Y * 0.5

        centerX = math.clamp(centerX, panelSize.X * 0.5, math.max(panelSize.X * 0.5, viewport.X - panelSize.X * 0.5))
        centerY = math.clamp(centerY, panelSize.Y * 0.5, math.max(panelSize.Y * 0.5, viewport.Y - panelSize.Y * 0.5))

        Main.Position = UDim2.fromOffset(centerX, centerY)
        MinimizedButton.Visible = false
        Main.Visible = true
        log("Panel restored.")
    end
end

keepConnection(MinimizeButton.Activated:Connect(function()
    setMinimized(true)
end))

keepConnection(MinimizedButton.Activated:Connect(function()
    if wasIconDragged() then
        return
    end
    setMinimized(false)
end))

keepConnection(CloseButton.Activated:Connect(function()
    setEnabled(false)
    if type(ENV.ALEMANHA_HUB_CLEANUP) == "function" then
        ENV.ALEMANHA_HUB_CLEANUP()
    else
        ScreenGui:Destroy()
    end
end))

-- Cleanup preserves the original combat logic's shutdown behavior.
ENV.ALEMANHA_HUB_CLEANUP = function()
    Settings.Enabled = false
    Settings.CounterEnabled = false

    for key, pending in pairs(PendingCounters) do
        pending.cancelled = true
        PendingCounters[key] = nil
    end
    CurrentParryContext = nil
    table.clear(SeenAttackKeys)
    table.clear(SeenHitboxSwings)

    if AutoBlockOwned and type(Block) == "table" then
        AutoBlockOwned = false
        BlockToken = BlockToken + 1
        pcall(Block.Unblock)
    end

    for _, connection in ipairs(Connections) do
        safeDisconnect(connection)
    end
    table.clear(Connections)

    for _, connections in pairs(CharacterConnections) do
        for _, connection in ipairs(connections) do
            safeDisconnect(connection)
        end
    end
    table.clear(CharacterConnections)

    pcall(function()
        ScreenGui:Destroy()
    end)
end

updateFooter()
log("Loaded. Combat page active. Auto Parry, Parry Rotation and Parry Distance are available.")
