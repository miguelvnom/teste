-- equipar_auto.lua (executa sozinho)

local inventario = {"Espada", "Escudo", "Poção"}
local equipados = {}

-- função pra equipar tudo
local function equiparTudo()
    equipados = {}
    for _, item in ipairs(inventario) do
        table.insert(equipados, item)
        print("Equipando item:", item)
    end
end

-- executa automaticamente
print("Inventario atual:")
for _, item in ipairs(inventario) do
    print("-", item)
end

equiparTudo()

print("\nItens equipados:")
for _, item in ipairs(equipados) do
    print("-", item)
end
