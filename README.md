# Tarea29_Protocolo


```mermaid
sequenceDiagram
    participant Cliente
    participant Servidor

    %% Inicio de la sesión
    Cliente->>Servidor: Conexión TCP
    Servidor-->>Cliente: Confirmación de conexión

    %% Primera operación
    Cliente->>Servidor: "SUMA|5|3|"
    Servidor-->>Cliente: "OK|8"
    Cliente->>Cliente: Mostrar resultado

    %% Segunda operación
    Cliente->>Servidor: "DIV|10|2|"
    Servidor-->>Cliente: "OK|5"
    Cliente->>Cliente: Mostrar resultado

    %% Operación con error
    Cliente->>Servidor: "DIV|10|0|"
    Servidor-->>Cliente: "ERROR|División entre cero no permitida"
    Cliente->>Cliente: Mostrar error

    %% Operación trigonométrica
    Cliente->>Servidor: "TRIG|30||SIN"
    Servidor-->>Cliente: "OK|0.5"
    Cliente->>Cliente: Mostrar resultado

    %% Operación financiera
    Cliente->>Servidor: "FIN|1000|5|INT_COMP"
    Servidor-->>Cliente: "OK|1276.28"
    Cliente->>Cliente: Mostrar resultado

    %% Cierre de la sesión
    Cliente->>Servidor: "HASTA LUEGO"
    Servidor-->>Cliente: Confirmación de cierre
    Cliente->>Cliente: Cierre de interfaz
