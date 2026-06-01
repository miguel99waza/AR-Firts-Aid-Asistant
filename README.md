# AR-Firts-Aid-Asistant
Tutorial guiado para realizar primeros auxilios
Movimientos para realizar compresiones
using UnityEngine;

public class SimpleCPRMovement : MonoBehaviour
{
    [Header("Parte del cuerpo que se mueve")]
    public Transform bodyPart;        // Ej: el torso, la mano o todo el personaje
    public Vector3 moveDirection = Vector3.down; // Dirección de la compresión
    public float depth = 0.05f;       // Cuánto se hunde (metros)
    public float speed = 2f;          // Velocidad del movimiento (ciclos/segundo)

    private Vector3 startPos;
    private float timer;

    void Start()
    {
        if (bodyPart == null)
            bodyPart = transform;

        startPos = bodyPart.localPosition;
    }

    void Update()
    {
        // Movimiento senoidal: sube y baja continuamente
        timer += Time.deltaTime * speed * Mathf.PI * 2; // para un ciclo suave
        float offsetY = Mathf.Sin(timer) * depth;

        // Aplicar movimiento solo en la dirección deseada
        bodyPart.localPosition = startPos + moveDirection.normalized * offsetY;
    }

    public void StartCPR()
    {
        enabled = true;
        timer = 0f;
    }

    public void StopCPR()
    {
        enabled = false;
        bodyPart.localPosition = startPos; // vuelve a la posición original
    }
}
