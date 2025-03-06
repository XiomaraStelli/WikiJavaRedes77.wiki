Welcome to the WikiJavaRedes77 wiki!
# 📖 Wiki: Clases de Redes en Java  

## 🌍 Introducción  
Java proporciona varias clases en el paquete `java.net` para desarrollar aplicaciones en red, permitiendo comunicación mediante **Sockets, HTTP, UDP, y más**.  

## 📌 Clases Principales  

### 1️⃣ `Socket` (Cliente TCP)  
Permite la comunicación con un **servidor** usando TCP.  

```java
Socket socket = new Socket("127.0.0.1", 8080);
OutputStream salida = socket.getOutputStream();
salida.write("Hola servidor".getBytes());
socket.close();

