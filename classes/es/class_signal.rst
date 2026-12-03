:github_url: hide

.. _class_Signal:

Signal
======

Un tipo incorporado que representa una señal de un :ref:`Object<class_Object>`.

.. rst-class:: classref-introduction-group

Descripción
----------------------

**Signal** es un tipo :ref:`Variant<class_Variant>` integrado que representa una señal de una instancia de :ref:`Object<class_Object>`. Al igual que todos los tipos :ref:`Variant<class_Variant>`, puede almacenarse en variables y pasarse a funciones. Las señales permiten que todos los :ref:`Callable<class_Callable>` conectados (y, por extensión, sus respectivos objetos) escuchen y reaccionen a eventos sin necesidad de hacer referencia directa unos a otros. Esto hace que el código sea más flexible y fácil de gestionar. Puedes comprobar si un :ref:`Object<class_Object>` tiene una señal con un nombre determinado mediante :ref:`Object.has_signal()<class_Object_method_has_signal>`.

En GDScript, las señales se pueden declarar con la palabra clave ``signal``. En C#, se puede utilizar el atributo ``[Signal]`` en un delegado.


.. tabs::

 .. code-tab:: gdscript

    signal attacked

    # Se pueden declarar argumentos adicionales.
    # Estos argumentos deben pasarse al emitir la señal.
    signal item_dropped(item_name, amount)

 .. code-tab:: csharp

    [Signal]
    delegate void AttackedEventHandler();

    // Se pueden declarar argumentos adicionales.
    // Estos argumentos deben pasarse al emitir la señal.
    [Signal]
    delegate void ItemDroppedEventHandler(string itemName, int amount);



Conectar una señal es una de las operaciones más comunes en Godot y la API ofrece muchas opciones para hacerlo, que se describen más adelante. El bloque de código a continuación muestra el enfoque recomendado.


.. tabs::

 .. code-tab:: gdscript

    func _ready():
        var button = Button.new()
        # Aquí, `button_down` es un tipo de variante de Signal, y por lo tanto llamamos al método Signal.connect(), no a Object.connect().
        # Consulta la explicación siguiente para obtener una descripción más detallada de la API.
        button.button_down.connect(_on_button_down)

        # Se asume que existe una clase `Player` que define una señal `hit`.
        var player = Player.new()
        # Volvemos a utilizar Signal.connect() y también usamos el método Callable.bind(),
        # que devuelve un nuevo Callable con los parámetros vinculados.
        player.hit.connect(_on_player_hit.bind("espada", 100))

    func _on_button_down():
        print("¡Botón pulsado!")

    func _on_player_hit(weapon_type, damage):
        print("Golpeado con el arma %s, que inflige %d de daño." % [weapon_type, damage])

 .. code-tab:: csharp

    public override void _Ready()
    {
        var button = new Button();
        // C# permite utilizar señales como eventos, por lo que podemos utilizar esta sintaxis habitual:
        button.ButtonDown += OnButtonDown;

        // Se asume que existe una clase `Player` que define una señal `Hit`.
        var player = new Player();
        // Podemos utilizar expresiones lambda cuando necesitamos vincular parámetros adicionales.
        player.Hit += () => OnPlayerHit("espada", 100);
    }

    private void OnButtonDown()
    {
        GD.Print("¡Botón pulsado!");
    }

    private void OnPlayerHit(string weaponType, int damage)
    {
        GD.Print($"Golpeado con el arma {weaponType}, que inflige {damage} de daño.");
    }



\ ``Object.connect()`` **o** ``Signal.connect()``\ **?**\ 

Como se ha visto anteriormente, el método recomendado para conectar señales no es :ref:`Object.connect()<class_Object_method_connect>`. El siguiente bloque de código muestra las cuatro opciones para conectar señales, utilizando tanto el método heredado como el método recomendado :ref:`connect()<class_Signal_method_connect>`, y tanto un :ref:`Callable<class_Callable>` implícito como uno definido manualmente.


.. tabs::

 .. code-tab:: gdscript

    func _ready():
        var button = Button.new()
        # Opción 1: Object.connect() con un Callable implícito para la función definida.
        button.connect("button_down", _on_button_down)
        # Opción 2: Object.connect() con un Callable construido mediante un objeto de destino y un nombre de método.
        button.connect("button_down", Callable(self, "_on_button_down"))
        # Opción 3: Signal.connect() con un Callable implícito para la función definida.
        button.button_down.connect(_on_button_down)
        # Opción 4: Signal.connect() con un Callable construido mediante un objeto de destino y un nombre de método.
        button.button_down.connect(Callable(self, "_on_button_down"))

    func _on_button_down():
        print("¡Botón pulsado!")

 .. code-tab:: csharp

    public override void _Ready()
    {
        var button = new Button();
        // Opción 1: En C#, podemos usar señales como eventos y conectarnos con esta sintaxis habitual:
        button.ButtonDown += OnButtonDown;
        // Opción 2: GodotObject.Connect() con un Callable construido a partir de un grupo de métodos.
        button.Connect(Button.SignalName.ButtonDown, Callable.From(OnButtonDown));
        // Opción 3: GodotObject.Connect() con un Callable construido mediante un objeto de destino y un nombre de método.
        button.Connect(Button.SignalName.ButtonDown, new Callable(this, MethodName.OnButtonDown));
    }

    private void OnButtonDown()
    {
        GD.Print("¡Botón pulsado!");
    }



Aunque todas las opciones tienen el mismo resultado (la señal :ref:`BaseButton.button_down<class_BaseButton_signal_button_down>` de ``button`` se conectará a ``_on_button_down``), la **opción 3** ofrece la mejor validación: se mostrará un error en tiempo de compilación si no se ha definido la señal **Signal** ``button_down`` o el :ref:`Callable<class_Callable>` ``_on_button_down``. Por otro lado, la **opción 2** solo depende de nombres de strings y solo puede validar los nombres en tiempo de ejecución: se producirá un error de tiempo de ejecución si ``"button_down"`` no es una señal o si ``"_on_button_down"`` no es un método del objeto ``self``. El principal motivo para usar las opciones 1, 2 o 4 sería necesitar strings (por ejemplo, para conectar señales mediante código a partir de strings leídos de un archivo de configuración). De lo contrario, la opción 3 es el método recomendado y más rápido.

\ **Vincular y pasar parámetros:**\ 

La sintaxis para vincular parámetros utiliza :ref:`Callable.bind()<class_Callable_method_bind>`, que devuelve una copia de :ref:`Callable<class_Callable>` con sus parámetros vinculados.

Al llamar a :ref:`emit()<class_Signal_method_emit>` o :ref:`Object.emit_signal()<class_Object_method_emit_signal>`, también se pueden pasar los parámetros de la señal. Los siguientes ejemplos muestran la relación entre estos parámetros y los parámetros vinculados.


.. tabs::

 .. code-tab:: gdscript

    func _ready():
        # Se asume que existe una clase `Player` que define una señal `hit`.
        var player = Player.new()
        # Uso de Callable.bind().
        player.hit.connect(_on_player_hit.bind("espada", 100))

        # Los parámetros añadidos al emitir la señal se pasan primero.
        player.hit.emit("Señor oscuro", 5)

    # Pasamos dos argumentos al emitir (`hit_by`, `level`),
    # y vinculamos otros dos al conectar (`weapon_type`, `damage`).
    func _on_player_hit(hit_by, level, weapon_type, damage):
        print("Golpeado por %s (nivel %d) con el arma %s, que inflige %d de daño." % [hit_by, level, weapon_type, damage])

 .. code-tab:: csharp

    public override void _Ready()
    {
        // Se asume que existe una clase `Player` que define una señal `Hit`.
        var player = new Player();
        // Utilizamos expresiones lambda que crean una clausura para capturar los parámetros adicionales.
        // La lambda solo recibe los parámetros definidos por el delegado de la señal.
        player.Hit += (hitBy, level) => OnPlayerHit(hitBy, level, "espada", 100);

        // Los parámetros añadidos al emitir la señal se pasan primero.
        player.EmitSignal(SignalName.Hit, "Señor oscuro", 5);
    }

    // Pasamos dos argumentos al emitir (`hit_by`, `level`),
    // y vinculamos dos al conectar (`weapon_type`, `damage`).
    private void OnPlayerHit(string hitBy, int level, string weaponType, int damage)
    {
        GD.Print($"Golpeado por {hitBy} (nivel {level}) con el arma {weaponType}, que inflige {damage} de daño.");
    }



\ **Nota:** En un contexto booleano, una señal se evalúa como ``false`` si es nula (consulta :ref:`is_null()<class_Signal_method_is_null>`). En caso contrario, siempre se evalúa como ``true``.

.. note::

	Hay diferencias notables cuando usa esta API con C#. Véase :ref:`doc_c_sharp_differences` para más información.

.. rst-class:: classref-introduction-group

Tutoriales
--------------------

- :doc:`Usar señales <../getting_started/step_by_step/signals>`

- `Bases de GDScript <../tutorials/scripting/gdscript/gdscript_basics.html#signals>`__

.. rst-class:: classref-reftable-group

Constructores
--------------------------

.. table::
   :widths: auto

   +-----------------------------+------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Signal<class_Signal>` | :ref:`Signal<class_Signal_constructor_Signal>`\ (\ )                                                                                     |
   +-----------------------------+------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Signal<class_Signal>` | :ref:`Signal<class_Signal_constructor_Signal>`\ (\ from\: :ref:`Signal<class_Signal>`\ )                                                 |
   +-----------------------------+------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Signal<class_Signal>` | :ref:`Signal<class_Signal_constructor_Signal>`\ (\ object\: :ref:`Object<class_Object>`, signal\: :ref:`StringName<class_StringName>`\ ) |
   +-----------------------------+------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-reftable-group

Métodos
--------------

.. table::
   :widths: auto

   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`               | :ref:`connect<class_Signal_method_connect>`\ (\ callable\: :ref:`Callable<class_Callable>`, flags\: :ref:`int<class_int>` = 0\ ) |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | |void|                              | :ref:`disconnect<class_Signal_method_disconnect>`\ (\ callable\: :ref:`Callable<class_Callable>`\ )                              |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | |void|                              | :ref:`emit<class_Signal_method_emit>`\ (\ ...\ ) |vararg| |const|                                                                |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Array<class_Array>`           | :ref:`get_connections<class_Signal_method_get_connections>`\ (\ ) |const|                                                        |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`StringName<class_StringName>` | :ref:`get_name<class_Signal_method_get_name>`\ (\ ) |const|                                                                      |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Object<class_Object>`         | :ref:`get_object<class_Signal_method_get_object>`\ (\ ) |const|                                                                  |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`               | :ref:`get_object_id<class_Signal_method_get_object_id>`\ (\ ) |const|                                                            |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`             | :ref:`has_connections<class_Signal_method_has_connections>`\ (\ ) |const|                                                        |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`             | :ref:`is_connected<class_Signal_method_is_connected>`\ (\ callable\: :ref:`Callable<class_Callable>`\ ) |const|                  |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`             | :ref:`is_null<class_Signal_method_is_null>`\ (\ ) |const|                                                                        |
   +-------------------------------------+----------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-reftable-group

Operadores
--------------------

.. table::
   :widths: auto

   +-------------------------+-------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>` | :ref:`operator !=<class_Signal_operator_neq_Signal>`\ (\ right\: :ref:`Signal<class_Signal>`\ ) |
   +-------------------------+-------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>` | :ref:`operator ==<class_Signal_operator_eq_Signal>`\ (\ right\: :ref:`Signal<class_Signal>`\ )  |
   +-------------------------+-------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de constructores
------------------------------------------------------------

.. _class_Signal_constructor_Signal:

.. rst-class:: classref-constructor

:ref:`Signal<class_Signal>` **Signal**\ (\ ) :ref:`🔗<class_Signal_constructor_Signal>`

Construye una **Signal** vacía sin ningún objeto ni nombre de señal vinculado.

.. rst-class:: classref-item-separator

----

.. rst-class:: classref-constructor

:ref:`Signal<class_Signal>` **Signal**\ (\ from\: :ref:`Signal<class_Signal>`\ )

Construye una **Signal** como copia de la **Signal** dada.

.. rst-class:: classref-item-separator

----

.. rst-class:: classref-constructor

:ref:`Signal<class_Signal>` **Signal**\ (\ object\: :ref:`Object<class_Object>`, signal\: :ref:`StringName<class_StringName>`\ )

Crea un objeto **Signal** que hace referencia a una señal llamada ``signal`` en el ``object`` especificado.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de métodos
------------------------------------------------

.. _class_Signal_method_connect:

.. rst-class:: classref-method

:ref:`int<class_int>` **connect**\ (\ callable\: :ref:`Callable<class_Callable>`, flags\: :ref:`int<class_int>` = 0\ ) :ref:`🔗<class_Signal_method_connect>`

Connects this signal to the specified ``callable``. Optional ``flags`` can be also added to configure the connection's behavior (see :ref:`ConnectFlags<enum_Object_ConnectFlags>` constants). You can provide additional arguments to the connected ``callable`` by using :ref:`Callable.bind()<class_Callable_method_bind>`. Returns :ref:`@GlobalScope.OK<class_@GlobalScope_constant_OK>` if the signal was successfully connected, or :ref:`@GlobalScope.ERR_INVALID_PARAMETER<class_@GlobalScope_constant_ERR_INVALID_PARAMETER>` if the :ref:`Callable<class_Callable>` is null or invalid.

A signal can only be connected once to the same :ref:`Callable<class_Callable>`. If the signal is already connected, this method returns :ref:`@GlobalScope.ERR_INVALID_PARAMETER<class_@GlobalScope_constant_ERR_INVALID_PARAMETER>` and prints an error, unless the signal is connected with :ref:`Object.CONNECT_REFERENCE_COUNTED<class_Object_constant_CONNECT_REFERENCE_COUNTED>`. To prevent this, use :ref:`is_connected()<class_Signal_method_is_connected>` first to check for existing connections.

::

    for button in $Buttons.get_children():
        button.pressed.connect(_on_pressed.bind(button))

    func _on_pressed(button):
        print(button.name, " was pressed")

\ **Note:** If the ``callable``'s object is freed, the connection will be lost.

.. rst-class:: classref-item-separator

----

.. _class_Signal_method_disconnect:

.. rst-class:: classref-method

|void| **disconnect**\ (\ callable\: :ref:`Callable<class_Callable>`\ ) :ref:`🔗<class_Signal_method_disconnect>`

Disconnects this signal from the specified :ref:`Callable<class_Callable>`. If the connection does not exist, prints an error. Use :ref:`is_connected()<class_Signal_method_is_connected>` to make sure that the connection exists.

.. rst-class:: classref-item-separator

----

.. _class_Signal_method_emit:

.. rst-class:: classref-method

|void| **emit**\ (\ ...\ ) |vararg| |const| :ref:`🔗<class_Signal_method_emit>`

Emite esta señal. Todos los :ref:`Callable<class_Callable>`\ s conectados a esta señal se activarán. Este método admite un número variable de argumentos, por lo que los parámetros se pueden pasar como una lista separada por comas.

.. rst-class:: classref-item-separator

----

.. _class_Signal_method_get_connections:

.. rst-class:: classref-method

:ref:`Array<class_Array>` **get_connections**\ (\ ) |const| :ref:`🔗<class_Signal_method_get_connections>`

Returns an :ref:`Array<class_Array>` of connections for this signal. Each connection is represented as a :ref:`Dictionary<class_Dictionary>` that contains three entries:

- ``signal`` is a reference to this signal;

- ``callable`` is a reference to the connected :ref:`Callable<class_Callable>`;

- ``flags`` is a combination of :ref:`ConnectFlags<enum_Object_ConnectFlags>`.

.. rst-class:: classref-item-separator

----

.. _class_Signal_method_get_name:

.. rst-class:: classref-method

:ref:`StringName<class_StringName>` **get_name**\ (\ ) |const| :ref:`🔗<class_Signal_method_get_name>`

Devuelve el nombre de esta señal.

.. rst-class:: classref-item-separator

----

.. _class_Signal_method_get_object:

.. rst-class:: classref-method

:ref:`Object<class_Object>` **get_object**\ (\ ) |const| :ref:`🔗<class_Signal_method_get_object>`

Devuelve el objeto que emite esta señal.

.. rst-class:: classref-item-separator

----

.. _class_Signal_method_get_object_id:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_object_id**\ (\ ) |const| :ref:`🔗<class_Signal_method_get_object_id>`

Devuelve el ID del objeto que emite esta señal (véase :ref:`Object.get_instance_id()<class_Object_method_get_instance_id>`).

.. rst-class:: classref-item-separator

----

.. _class_Signal_method_has_connections:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **has_connections**\ (\ ) |const| :ref:`🔗<class_Signal_method_has_connections>`

Devuelve ``true`` si algún :ref:`Callable<class_Callable>` está conectado a esta señal.

.. rst-class:: classref-item-separator

----

.. _class_Signal_method_is_connected:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **is_connected**\ (\ callable\: :ref:`Callable<class_Callable>`\ ) |const| :ref:`🔗<class_Signal_method_is_connected>`

Devuelve ``true`` si el :ref:`Callable<class_Callable>` especificado está conectado a esta señal.

.. rst-class:: classref-item-separator

----

.. _class_Signal_method_is_null:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **is_null**\ (\ ) |const| :ref:`🔗<class_Signal_method_is_null>`

Devuelve ``true`` si esta **Signal** no tiene objeto y el nombre de la señal está vacío. Equivalente a ``signal == Signal()``.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de operadores
------------------------------------------------------

.. _class_Signal_operator_neq_Signal:

.. rst-class:: classref-operator

:ref:`bool<class_bool>` **operator !=**\ (\ right\: :ref:`Signal<class_Signal>`\ ) :ref:`🔗<class_Signal_operator_neq_Signal>`

Devuelve ``true`` si las señales no comparten el mismo objeto y nombre.

.. rst-class:: classref-item-separator

----

.. _class_Signal_operator_eq_Signal:

.. rst-class:: classref-operator

:ref:`bool<class_bool>` **operator ==**\ (\ right\: :ref:`Signal<class_Signal>`\ ) :ref:`🔗<class_Signal_operator_eq_Signal>`

Devuelve ``true`` si ambas señales comparten el mismo objeto y nombre.

.. |virtual| replace:: :abbr:`virtual (Normalmente, este método debería ser sobreescrito por el usuario para que tenga algún efecto.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Este método no tiene efectos secundarios. No modifica ninguna de las variables miembro de la instancia.)`
.. |vararg| replace:: :abbr:`vararg (Este método permite agregar cualquier número de argumentos después de los descritos aquí.)`
.. |constructor| replace:: :abbr:`constructor (Este método se utiliza para construir un tipo.)`
.. |static| replace:: :abbr:`static (Este método no necesita una instancia para ser llamado, por lo que puede llamarse directamente utilizando el nombre de la clase.)`
.. |operator| replace:: :abbr:`operator (Este método describe un operador válido para usar con este tipo como operando izquierdo.)`
.. |bitfield| replace:: :abbr:`BitField (Este valor es un entero compuesto como una máscara de bits de las siguientes banderas.)`
.. |void| replace:: :abbr:`void (Sin valor de retorno.)`
