-- simulando um botão e inventário em lua puro

local inventario = {"Espada", "Escudo", "Poção"}
local equipados = {}

-- função que equipa tudo do inventário
local function equiparTudo()
    equipados = {} -- limpa antes
    for _, item in ipairs(inventario) do
        table.insert(equipados, item)
        print("Equipando item:", item)
    end
end

-- simulação de botão
local function mostrarBotao()
    print("[BOTAO: EQUIPAR TUDO]")
    print("Digite '1' e aperte Enter pra clicar no botao:")
    local input = io.read()

    if input == "1" then
        equiparTudo()
    else
        print("Botao nao clicado, nada aconteceu.")
    end
end

-- inventário inicial
print("Inventario atual:")
for _, item in ipairs(inventario) do
    print("-", item)
end

mostrarBotao()

print("\nItens equipados:")
for _, item in ipairs(equipados) do
    print("-", item)
end
