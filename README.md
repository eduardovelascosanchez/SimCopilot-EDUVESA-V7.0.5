# SimCopilot EDUVESA V7.0.5

Incluye 65 escenarios PALS/NRP, secuencia por fases, control local y control remoto del instructor mediante una conexión WebRTC entre dos dispositivos.

## Uso remoto

1. En el dispositivo que muestra el monitor, inicie un escenario.
2. Abra `Panel instructor`, PIN `2026` y pulse `Crear sesión en monitor`.
3. En el segundo dispositivo abra la misma página, entre al panel e introduzca el código `SIM-XXXXXX`.
4. Desde el segundo dispositivo puede modificar FC, SpO₂, TA, FR, ETCO₂ y ritmo; avanzar fase; activar error o evento sorpresa; iniciar deterioro y finalizar.

La conexión remota utiliza PeerJS Cloud para señalización y WebRTC para el canal de datos. Requiere internet durante el enlace entre dispositivos. El simulador local y la PWA continúan funcionando sin conexión, salvo la función remota.

## GitHub Pages

Suba todos los archivos a la raíz del repositorio y publique desde `main` / `(root)`.
