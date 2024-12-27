def minutos_a_horas(minutos):
    # Calcular horas dividiendo los minutos entre 60
    horas = minutos / 60
    # Obtener las horas enteras
    horas_enteras = int(horas)
    # Calcular los minutos restantes
    minutos_restantes = int((horas - horas_enteras) * 60)
    
    return f"{horas_enteras} horas y {minutos_restantes} minutos"

# Ejemplos de uso
minutos_test = [90, 145, 60, 30, 200]

for mins in minutos_test:
    print(f"{mins} minutos son {minutos_a_horas(mins)}")