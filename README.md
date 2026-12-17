usuarios = {
    "1001": {"nombre": "Carlos", "pin": "1234", "saldo": 500.0, "historial": []},
    "1002": {"nombre": "Ana", "pin": "4321", "saldo": 1200.0, "historial": []},
    "1003": {"nombre": "Luis", "pin": "5678", "saldo": 300.0, "historial": []}
}

ejecutando = True

while ejecutando:
    print("\n=== CAJERO AUTOMATICO ===")
    cuenta = input("Ingrese su numero de cuenta (o 'salir' para cerrar): ").strip()

    if cuenta.lower() == "salir":
        print("Sistema finalizado.")
        ejecutando = False
        continue

    if cuenta not in usuarios:
        print("Numero de cuenta no encontrado.")
        continue

    intentos = 3
    acceso = False

    while intentos > 0:
        pin_ingresado = input("Ingrese su PIN: ").strip()
        if pin_ingresado == usuarios[cuenta]["pin"]:
            acceso = True
            break
        else:
            intentos -= 1
            print(f"PIN incorrecto. Intentos restantes: {intentos}")

    if not acceso:
        print("Cuenta bloqueada temporalmente por exceso de intentos.")
        continue

    sesion_activa = True
    total_depositado = 0.0
    total_retirado = 0.0
    nombre = usuarios[cuenta]["nombre"]

    print(f"\nBienvenido, {nombre}.")

    while sesion_activa:
        print("\n--- MENU PRINCIPAL ---")
        print("1. Consultar saldo")
        print("2. Depositar dinero")
        print("3. Retirar dinero")
        print("4. Ver historial de transacciones")
        print("5. Cambiar PIN")
        print("6. Cerrar sesion")

        opcion = input("Seleccione una opcion: ").strip()

        if opcion == "1":
            print(f"Saldo actual: ${usuarios[cuenta]['saldo']:.2f}")

        elif opcion == "2":
            entrada = input("Ingrese el monto a depositar: ").strip()
            try:
                monto = float(entrada)
                if monto > 0:
                    usuarios[cuenta]["saldo"] += monto
                    total_depositado += monto
                    usuarios[cuenta]["historial"].append(f"Deposito: +${monto:.2f}")
                    print(f"Deposito exitoso. Nuevo saldo: ${usuarios[cuenta]['saldo']:.2f}")
                else:
                    print("El monto debe ser mayor a cero.")
            except ValueError:
                print("Monto invalido.")

        elif opcion == "3":
            entrada = input("Ingrese el monto a retirar: ").strip()
            try:
                monto = float(entrada)
                if monto <= 0:
                    print("El monto debe ser mayor a cero.")
                elif monto > usuarios[cuenta]["saldo"]:
                    print("Fondos insuficientes.")
                else:
                    usuarios[cuenta]["saldo"] -= monto
                    total_retirado += monto
                    usuarios[cuenta]["historial"].append(f"Retiro: -${monto:.2f}")
                    print(f"Retiro exitoso. Nuevo saldo: ${usuarios[cuenta]['saldo']:.2f}")
            except ValueError:
                print("Monto invalido.")

        elif opcion == "4":
            print(f"\n--- HISTORIAL DE {nombre.upper()} ---")
            if len(usuarios[cuenta]["historial"]) == 0:
                print("No hay transacciones registradas.")
            else:
                for movimiento in usuarios[cuenta]["historial"]:
                    print(f"- {movimiento}")
            print(f"Total depositado en esta sesion: ${total_depositado:.2f}")
            print(f"Total retirado en esta sesion: ${total_retirado:.2f}")

        elif opcion == "5":
            pin_actual = input("Ingrese su PIN actual: ").strip()
            if pin_actual == usuarios[cuenta]["pin"]:
                nuevo_pin = input("Ingrese el nuevo PIN de 4 digitos: ").strip()
                if len(nuevo_pin) == 4 and nuevo_pin.isdigit():
                    usuarios[cuenta]["pin"] = nuevo_pin
                    usuarios[cuenta]["historial"].append("Cambio de PIN realizado")
                    print("PIN actualizado correctamente.")
                else:
                    print("El nuevo PIN debe contener exactamente 4 digitos numericos.")
            else:
                print("PIN actual incorrecto.")

        elif opcion == "6":
            print(f"Sesion cerrada. Total depositado: ${total_depositado:.2f} | Total retirado: ${total_retirado:.2f}")
            sesion_activa = False

        else:
            print("Opcion no valida. Intente de nuevo.")
