class GestorObjetivos:
    def __init__(self):
        self.objetivos = []
        
    def agregar_objetivo(self, objetivo):
        self.objetivos.append(objetivo)
        print(f"✓ Objetivo agregado: {objetivo}")
        
    def listar_objetivos(self):
        if not self.objetivos:
            print("No hay objetivos registrados.")
        else:
            print("\n=== LISTA DE OBJETIVOS ===")
            for i, objetivo in enumerate(self.objetivos, 1):
                print(f"{i}. {objetivo}")
            print("========================")
            
    def eliminar_objetivo(self, indice):
        try:
            objetivo_eliminado = self.objetivos.pop(indice - 1)
            print(f"✓ Objetivo eliminado: {objetivo_eliminado}")
        except:
            print("❌ Índice no válido")

# Crear instancia de gestor
gestor = GestorObjetivos()

# Ejemplos de uso
gestor.agregar_objetivo("Aprender Python")
gestor.agregar_objetivo("Dominar Pandas")
gestor.agregar_objetivo("Crear proyecto de ML")
gestor.agregar_objetivo("Practicar visualización de datos")

# Mostrar lista
gestor.listar_objetivos()

# Eliminar un objetivo
gestor.eliminar_objetivo(2)

# Mostrar lista actualizada
gestor.listar_objetivos()