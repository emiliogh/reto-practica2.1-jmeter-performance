PRUEBA PERFOMANCE SOFKA – EJERCICIO 1

SCRIPT DE PRUEBAS DE CARGA CON JMETER

Autor: Walter Emilio Cardona Anchundia

Descripción

Se desarrolló un script de pruebas de carga utilizando Apache JMeter para evaluar el comportamiento y desempeño de un servicio REST bajo concurrencia controlada.

Objetivo

Simular múltiples usuarios concurrentes realizando peticiones de autenticación al servicio FakeStoreAPI con el fin de medir tiempos de respuesta, throughput y estabilidad del servicio.

Herramientas utilizadas

* Apache JMeter 5.x
* FakeStoreAPI
* CSV Data Set Config

Configuración de la prueba

* Usuarios concurrentes: 20
* Ramp-Up: 10 segundos
* Duración: 60 segundos
* Método HTTP: POST
* Endpoint: https://fakestoreapi.com/auth/login
* Datos de entrada: archivo CSV con credenciales

Elementos implementados

* Thread Group
* CSV Data Set Config
* HTTP Request
* HTTP Header Manager
* Response Assertions
* Summary Report
* Aggregate Report
* View Results Tree
* Response Time Graph

Validaciones realizadas

* Código HTTP esperado: 201
* Verificación de respuesta satisfactoria
* Verificación de generación de token de autenticación

Resultados obtenidos

Durante la ejecución se registraron aproximadamente:

* 20 usuarios concurrentes
* Throughput cercano a 40 transacciones por segundo (TPS)
* Tasa de error: 0%
* Tiempo promedio de respuesta: aproximadamente 425 ms

Archivos entregados

* Script JMeter (.jmx)
* Archivo de datos (.csv)
* README.txt
* conclusiones.txt
