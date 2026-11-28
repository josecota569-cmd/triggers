# triggers
triggers

Tipos de triggers

• DML (Data Manipulation Language): Se activan ante operaciones sobre los datos: INSERT, UPDATE o DELETE. Suelen ejecutarse BEFORE / FOR / AFTER (antes o después de la acción) o INSTEAD OF (en lugar de la acción original, útil en vistas o tablas complejas).
• DDL (Data Definition Language): Se disparan ante cambios en la estructura de la base de datos, como CREATE, ALTER o DROP.
• LOGON (Inicio de sesión): Se ejecutan cuando un usuario abre una sesión en el servidor de base de datos

Usos comunes y precauciones

• Usos: Registrar auditorías de cambios, calcular valores o actualizar campos derivados (como totales o inventarios), validar reglas de negocio y mantener la consistencia de los datos
Precauciones: No aceptan parámetros ni permiten usar COMMIT o ROLLBACK directamente dentro del disparador, y su uso excesivo o mal optimizado puede afectar el rendimiento o provocar recursividad
Crea un desencadenador DML, DDL o logon. Un desencadenador es un tipo especial de procedimiento almacenado que se ejecuta automáticamente cuando se produce un evento en el servidor de bases de datos. Los desencadenadores DML se ejecutan cuando un usuario intenta modificar datos mediante un evento de lenguaje de manipulación de datos (DML). Los eventos DML son INSERTinstrucciones , UPDATEo DELETE en una tabla o vista. Estos desencadenadores se activan cuando se desencadena cualquier evento válido, con independencia de que las filas de la tabla se vean o no afectadas. Para más información, consulte DML Triggers.

Los desencadenadores DDL se ejecutan en respuesta a varios eventos del lenguaje de definición de datos (DDL). Estos eventos corresponden principalmente a instrucciones Transact-SQL CREATE, ALTER, y DROP y a determinados procedimientos almacenados del sistema que realizan operaciones similares a DDL.

Los desencadenadores de inicio de sesión se activan en respuesta al LOGON evento que se genera cuando se establece la sesión de un usuario. Puede crear desencadenadores directamente a partir de instrucciones de Transact-SQL o de métodos de ensamblados creados en Common Language Runtime (CLR) de Microsoft .NET Framework y cargados en una instancia de SQL Server. SQL Server permite crear varios desencadenadores para cualquier instrucción específica.
