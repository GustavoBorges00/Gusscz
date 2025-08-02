local ESP_ENABLED = true
local TEAM_CHECK = true
local ESP_RANGE = 300.0

local teamColors = {
    [1] = {r = 0, g = 255, b = 0},     -- Time 1
    [2] = {r = 255, g = 0, b = 0},     -- Time 2
    [0] = {r = 255, g = 255, b = 255}  -- Sem time
}

function GetPlayerTeam(playerId)
    return GetPedRelationshipGroupHash(GetPlayerPed(playerId)) % 3
end

function DrawText3D(x, y, z, text, color)
    local onScreen, _x, _y = World3dToScreen2d(x, y, z + 1.0)
    if onScreen then
        SetTextScale(0.35, 0.35)
        SetTextFont(4)
        SetTextProportional(1)
        SetTextColour(color.r, color.g, color.b, 255)
        SetTextEntry("STRING")
        SetTextCentre(true)
        AddTextComponentString(text)
        DrawText(_x, _y)
    end
end

Citizen.CreateThread(function()
    while true do
        Wait(0)
        if ESP_ENABLED then
            local myPed = PlayerPedId()
            local myCoords = GetEntityCoords(myPed)
            local myTeam = GetPlayerTeam(PlayerId())

            for i = 0, 255 do
                if NetworkIsPlayerActive(i) and i ~= PlayerId() then
                    local targetPed = GetPlayerPed(i)
                    if DoesEntityExist(targetPed) then
                        local targetCoords = GetEntityCoords(targetPed)
                        local dist = #(myCoords - targetCoords)

                        if dist < ESP_RANGE then
                            local targetTeam = GetPlayerTeam(i)
                            if not TEAM_CHECK or targetTeam ~= myTeam then
                                local color = teamColors[targetTeam] or teamColors[0]
                                local name = GetPlayerName(i)
                                DrawText3D(targetCoords.x, targetCoords.y, targetCoords.z, name, color)
                                LogESPDetection(name, dist)
                            end
                        end
                    end
                end
            end
        end
    end
end)

RegisterCommand("esp", function()
    ESP_ENABLED = not ESP_ENABLED
    TriggerEvent("chat:addMessage", {
        args = { "[ESP]", ESP_ENABLED and "^2Ativado" or "^1Desativado" }
    })
end, false)

RegisterCommand("esp_teamcheck", function()
    TEAM_CHECK = not TEAM_CHECK
    TriggerEvent("chat:addMessage", {
        args = { "[ESP]", TEAM_CHECK and "^2TeamCheck ON" or "^1TeamCheck OFF" }
    })
end, false)
