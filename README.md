#  📚​ Secure Application-AREP

1. Ya con la instancia creada empezaremos las configuraciones siguiendo el tutorial

<p align="center"> 
<img width="655" height="317" alt="image" src="https://github.com/user-attachments/assets/00c3e8e3-8551-40cf-8821-80a4491683be" />
</p>

2. Seguimos con los comandos que nos presenta el tutorial, primero actualizamos el sistema:

<p align="center"> 
<img width="869" height="339" alt="image" src="https://github.com/user-attachments/assets/bfb37a0a-d8bf-4866-8a27-78affb2223ff" />
</p>

3. Instalamos Apache y comprobamos que funcione:

<p align="center"> 
<img width="917" height="197" alt="image" src="https://github.com/user-attachments/assets/6e5b0835-cad9-4cb6-a9df-384b86eae990" />
</p>
<p align="center"> 
<img width="376" height="155" alt="image" src="https://github.com/user-attachments/assets/d19e4a99-297c-466a-a285-ae059d6f7cac" />
</p>


4. Instalamos PHP y lo probamos:

<p align="center"> 
<img width="899" height="216" alt="image" src="https://github.com/user-attachments/assets/aac9f1e1-4c03-45f4-843f-884ca02bb0aa" />
</p>


<p align="center"> 
<img width="1332" height="684" alt="image" src="https://github.com/user-attachments/assets/3af4ae52-f344-4aba-b48d-f400ee76cd02" />
</p>

5. Instalamos MariaDB:

<p align="center"> 
<img width="959" height="235" alt="image" src="https://github.com/user-attachments/assets/3f678867-11a8-46bf-9182-b01cade03d75" />
</p>

6. Instalamos phpMyAdmin:

   
<p align="center"> 
<img width="616" height="137" alt="image" src="https://github.com/user-attachments/assets/d20e3675-db05-4c03-9846-6eeb01cc9896" />

7. Sequimos con todo el tutorial hasta terminarlo, luego continuamos con Backend Spring Boot (CRUD-AREP) + MySQL en EC2

- Código base del backend: CRUD-AREP
   Repo: https://github.com/saracgarcia3/CRUD-AREP

**🔍​ Arquitectura**

- EC2 Spring (t2.micro, Amazon Linux 2023): expone 8081 al público (mapeado al 8080 del contenedor).
- EC2 MySQL (t2.micro, Amazon Linux 2023): expone 3306 solo para la IP pública de EC2 Spring.

▶️​ Pruebas

- http://localhost:8080/api/properties:
<p align="center"> 
<img width="531" height="247" alt="image" src="https://github.com/user-attachments/assets/07d28a78-6d9a-4e84-835e-845e538cfe74" />
</p>

  


