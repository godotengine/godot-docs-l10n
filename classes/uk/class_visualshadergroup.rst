:github_url: hide

.. _class_VisualShaderGroup:

VisualShaderGroup
=================

**Успадковує:** :ref:`Resource<class_Resource>` **<** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Повторно використовувана група :ref:`VisualShaderNode<class_VisualShaderNode>`, подібна до функції в програмуванні.

.. rst-class:: classref-introduction-group

Опис
--------

**VisualShaderGroup** інкапсулює граф :ref:`VisualShaderNode<class_VisualShaderNode>` у повторно використовуваний компонент. Вона визначає власні вхідні й вихідні порти, які стають інтерфейсом, коли група використовується як вузол :ref:`VisualShaderNodeGroup<class_VisualShaderNodeGroup>` усередині :ref:`VisualShader<class_VisualShader>` або іншої **VisualShaderGroup**.

Оскільки для кожної **VisualShaderGroup** створюється фактична шейдерна функція, можна використовувати лише глобальні вбудовані змінні. Вузли, пов’язані з Parameter і Varying, не дозволені.

Якщо група містить вузли, несумісні з контекстом шейдера, у якому вона використовується (наприклад, вузли частинок у просторовому шейдері), виходи групи без повідомлення використовуватимуть типові значення.

.. rst-class:: classref-reftable-group

Властивості
----------------------

.. table::
   :widths: auto

   +-----------------------------+--------------------------------------------------------------------------------------------+-----------------+
   | :ref:`String<class_String>` | :ref:`group_name<class_VisualShaderGroup_property_group_name>`                             | ``"NodeGroup"`` |
   +-----------------------------+--------------------------------------------------------------------------------------------+-----------------+
   | :ref:`int<class_int>`       | :ref:`input_port_count<class_VisualShaderGroup_property_input_port_count>`                 | ``0``           |
   +-----------------------------+--------------------------------------------------------------------------------------------+-----------------+
   | :ref:`String<class_String>` | :ref:`input_port_{index}/name<class_VisualShaderGroup_property_input_port_{index}/name>`   | ``""``          |
   +-----------------------------+--------------------------------------------------------------------------------------------+-----------------+
   | :ref:`int<class_int>`       | :ref:`input_port_{index}/type<class_VisualShaderGroup_property_input_port_{index}/type>`   | ``0``           |
   +-----------------------------+--------------------------------------------------------------------------------------------+-----------------+
   | :ref:`int<class_int>`       | :ref:`output_port_count<class_VisualShaderGroup_property_output_port_count>`               | ``0``           |
   +-----------------------------+--------------------------------------------------------------------------------------------+-----------------+
   | :ref:`String<class_String>` | :ref:`output_port_{index}/name<class_VisualShaderGroup_property_output_port_{index}/name>` | ``""``          |
   +-----------------------------+--------------------------------------------------------------------------------------------+-----------------+
   | :ref:`int<class_int>`       | :ref:`output_port_{index}/type<class_VisualShaderGroup_property_output_port_{index}/type>` | ``0``           |
   +-----------------------------+--------------------------------------------------------------------------------------------+-----------------+

.. rst-class:: classref-reftable-group

Методи
------------

.. table::
   :widths: auto

   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`add_node<class_VisualShaderGroup_method_add_node>`\ (\ node\: :ref:`VisualShaderNode<class_VisualShaderNode>`, position\: :ref:`Vector2<class_Vector2>`, id\: :ref:`int<class_int>`\ )                                       |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`attach_node_to_frame<class_VisualShaderGroup_method_attach_node_to_frame>`\ (\ id\: :ref:`int<class_int>`, frame\: :ref:`int<class_int>`\ )                                                                                  |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                          | :ref:`can_connect_nodes<class_VisualShaderGroup_method_can_connect_nodes>`\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ ) |const|   |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Error<enum_@GlobalScope_Error>`                            | :ref:`connect_nodes<class_VisualShaderGroup_method_connect_nodes>`\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ )                   |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`connect_nodes_forced<class_VisualShaderGroup_method_connect_nodes_forced>`\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ )     |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`detach_node_from_frame<class_VisualShaderGroup_method_detach_node_from_frame>`\ (\ id\: :ref:`int<class_int>`\ )                                                                                                             |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`disconnect_nodes<class_VisualShaderGroup_method_disconnect_nodes>`\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ )             |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                                      | :ref:`get_input_port_name<class_VisualShaderGroup_method_get_input_port_name>`\ (\ id\: :ref:`int<class_int>`\ ) |const|                                                                                                           |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PortType<enum_VisualShaderNode_PortType>`                  | :ref:`get_input_port_type<class_VisualShaderGroup_method_get_input_port_type>`\ (\ id\: :ref:`int<class_int>`\ ) |const|                                                                                                           |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`VisualShaderNode<class_VisualShaderNode>`                  | :ref:`get_node<class_VisualShaderGroup_method_get_node>`\ (\ id\: :ref:`int<class_int>`\ ) |const|                                                                                                                                 |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Array<class_Array>`\[:ref:`Dictionary<class_Dictionary>`\] | :ref:`get_node_connections<class_VisualShaderGroup_method_get_node_connections>`\ (\ ) |const|                                                                                                                                     |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PackedInt32Array<class_PackedInt32Array>`                  | :ref:`get_node_list<class_VisualShaderGroup_method_get_node_list>`\ (\ ) |const|                                                                                                                                                   |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Vector2<class_Vector2>`                                    | :ref:`get_node_position<class_VisualShaderGroup_method_get_node_position>`\ (\ id\: :ref:`int<class_int>`\ ) |const|                                                                                                               |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                                      | :ref:`get_output_port_name<class_VisualShaderGroup_method_get_output_port_name>`\ (\ id\: :ref:`int<class_int>`\ ) |const|                                                                                                         |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PortType<enum_VisualShaderNode_PortType>`                  | :ref:`get_output_port_type<class_VisualShaderGroup_method_get_output_port_type>`\ (\ id\: :ref:`int<class_int>`\ ) |const|                                                                                                         |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                                            | :ref:`get_valid_node_id<class_VisualShaderGroup_method_get_valid_node_id>`\ (\ ) |const|                                                                                                                                           |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                                      | :ref:`insert_input_port<class_VisualShaderGroup_method_insert_input_port>`\ (\ id\: :ref:`int<class_int>`, type\: :ref:`PortType<enum_VisualShaderNode_PortType>`, name\: :ref:`String<class_String>`\ )                           |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                                      | :ref:`insert_output_port<class_VisualShaderGroup_method_insert_output_port>`\ (\ id\: :ref:`int<class_int>`, type\: :ref:`PortType<enum_VisualShaderNode_PortType>`, name\: :ref:`String<class_String>`\ )                         |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                          | :ref:`is_node_connection<class_VisualShaderGroup_method_is_node_connection>`\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ ) |const| |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`move_input_port<class_VisualShaderGroup_method_move_input_port>`\ (\ from\: :ref:`int<class_int>`, to\: :ref:`int<class_int>`\ )                                                                                             |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`move_output_port<class_VisualShaderGroup_method_move_output_port>`\ (\ from\: :ref:`int<class_int>`, to\: :ref:`int<class_int>`\ )                                                                                           |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`remove_input_port<class_VisualShaderGroup_method_remove_input_port>`\ (\ id\: :ref:`int<class_int>`\ )                                                                                                                       |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`remove_node<class_VisualShaderGroup_method_remove_node>`\ (\ id\: :ref:`int<class_int>`\ )                                                                                                                                   |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`remove_output_port<class_VisualShaderGroup_method_remove_output_port>`\ (\ id\: :ref:`int<class_int>`\ )                                                                                                                     |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`replace_node<class_VisualShaderGroup_method_replace_node>`\ (\ id\: :ref:`int<class_int>`, new_class\: :ref:`StringName<class_StringName>`\ )                                                                                |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`set_input_port_name<class_VisualShaderGroup_method_set_input_port_name>`\ (\ id\: :ref:`int<class_int>`, name\: :ref:`String<class_String>`\ )                                                                               |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`set_input_port_type<class_VisualShaderGroup_method_set_input_port_type>`\ (\ id\: :ref:`int<class_int>`, type\: :ref:`PortType<enum_VisualShaderNode_PortType>`\ )                                                           |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`set_node_position<class_VisualShaderGroup_method_set_node_position>`\ (\ id\: :ref:`int<class_int>`, position\: :ref:`Vector2<class_Vector2>`\ )                                                                             |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`set_output_port_name<class_VisualShaderGroup_method_set_output_port_name>`\ (\ id\: :ref:`int<class_int>`, name\: :ref:`String<class_String>`\ )                                                                             |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                                           | :ref:`set_output_port_type<class_VisualShaderGroup_method_set_output_port_type>`\ (\ id\: :ref:`int<class_int>`, type\: :ref:`PortType<enum_VisualShaderNode_PortType>`\ )                                                         |
   +------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи властивостей
------------------------------------

.. _class_VisualShaderGroup_property_group_name:

.. rst-class:: classref-property

:ref:`String<class_String>` **group_name** = ``"NodeGroup"`` :ref:`🔗<class_VisualShaderGroup_property_group_name>`

.. rst-class:: classref-property-setget

- |void| **set_group_name**\ (\ value\: :ref:`String<class_String>`\ )
- :ref:`String<class_String>` **get_group_name**\ (\ )

Відображувана назва цієї групи. Ця назва показується як заголовок вузла :ref:`VisualShaderNodeGroup<class_VisualShaderNodeGroup>` у редакторі.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_property_input_port_count:

.. rst-class:: classref-property

:ref:`int<class_int>` **input_port_count** = ``0`` :ref:`🔗<class_VisualShaderGroup_property_input_port_count>`

.. rst-class:: classref-property-setget

- |void| **set_input_port_count**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_input_port_count**\ (\ )

Кількість вхідних портів, визначених для цієї групи. Зменшення масиву видаляє кінцеві порти разом із усіма створеними для них з’єднаннями.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_property_input_port_{index}/name:

.. rst-class:: classref-property

:ref:`String<class_String>` **input_port_{index}/name** = ``""`` :ref:`🔗<class_VisualShaderGroup_property_input_port_{index}/name>`

Назва вхідного порту з індексом ``index``. Вона використовується як назва параметра у створеній шейдерній функції, тому перетворюється на коректний ідентифікатор і робиться унікальною в межах групи.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_property_input_port_{index}/type:

.. rst-class:: classref-property

:ref:`int<class_int>` **input_port_{index}/type** = ``0`` :ref:`🔗<class_VisualShaderGroup_property_input_port_{index}/type>`

:ref:`PortType<enum_VisualShaderNode_PortType>` вхідного порту з індексом ``index``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_property_output_port_count:

.. rst-class:: classref-property

:ref:`int<class_int>` **output_port_count** = ``0`` :ref:`🔗<class_VisualShaderGroup_property_output_port_count>`

.. rst-class:: classref-property-setget

- |void| **set_output_port_count**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_output_port_count**\ (\ )

Кількість вихідних портів, визначених для цієї групи. Зменшення масиву видаляє кінцеві порти разом із усіма створеними для них з’єднаннями.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_property_output_port_{index}/name:

.. rst-class:: classref-property

:ref:`String<class_String>` **output_port_{index}/name** = ``""`` :ref:`🔗<class_VisualShaderGroup_property_output_port_{index}/name>`

Назва вихідного порту з індексом ``index``. Вона використовується як назва параметра у створеній шейдерній функції, тому перетворюється на коректний ідентифікатор і робиться унікальною в межах групи.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_property_output_port_{index}/type:

.. rst-class:: classref-property

:ref:`int<class_int>` **output_port_{index}/type** = ``0`` :ref:`🔗<class_VisualShaderGroup_property_output_port_{index}/type>`

:ref:`PortType<enum_VisualShaderNode_PortType>` вихідного порту з індексом ``index``.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи методів
--------------------------

.. _class_VisualShaderGroup_method_add_node:

.. rst-class:: classref-method

|void| **add_node**\ (\ node\: :ref:`VisualShaderNode<class_VisualShaderNode>`, position\: :ref:`Vector2<class_Vector2>`, id\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_add_node>`

Додає вказаний ``node`` до шейдера.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_attach_node_to_frame:

.. rst-class:: classref-method

|void| **attach_node_to_frame**\ (\ id\: :ref:`int<class_int>`, frame\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_attach_node_to_frame>`

Прикріплює задану вершину до заданої рами.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_can_connect_nodes:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **can_connect_nodes**\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_can_connect_nodes>`

Повертаємо ``true``, якщо вказані вершини та порти можуть бути підключені разом.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_connect_nodes:

.. rst-class:: classref-method

:ref:`Error<enum_@GlobalScope_Error>` **connect_nodes**\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_connect_nodes>`

З'єднує вказані вузли та порти.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_connect_nodes_forced:

.. rst-class:: classref-method

|void| **connect_nodes_forced**\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_connect_nodes_forced>`

З'єднує вказані вершини і порти, навіть якщо вони не можуть бути підключені. Таке з'єднання недійсне і не буде функціонувати належним чином.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_detach_node_from_frame:

.. rst-class:: classref-method

|void| **detach_node_from_frame**\ (\ id\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_detach_node_from_frame>`

Знімає задану вершину з рами її додається.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_disconnect_nodes:

.. rst-class:: classref-method

|void| **disconnect_nodes**\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_disconnect_nodes>`

З'єднує вказані вузли та порти.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_get_input_port_name:

.. rst-class:: classref-method

:ref:`String<class_String>` **get_input_port_name**\ (\ id\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_get_input_port_name>`

Повертає тип вхідного порту з заданим ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_get_input_port_type:

.. rst-class:: classref-method

:ref:`PortType<enum_VisualShaderNode_PortType>` **get_input_port_type**\ (\ id\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_get_input_port_type>`

Повертає тип вхідного порту з заданим ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_get_node:

.. rst-class:: classref-method

:ref:`VisualShaderNode<class_VisualShaderNode>` **get_node**\ (\ id\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_get_node>`

Повертає екземпляр вузла шейдера з указаним ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_get_node_connections:

.. rst-class:: classref-method

:ref:`Array<class_Array>`\[:ref:`Dictionary<class_Dictionary>`\] **get_node_connections**\ (\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_get_node_connections>`

Повертає список вибраних вузлів.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_get_node_list:

.. rst-class:: classref-method

:ref:`PackedInt32Array<class_PackedInt32Array>` **get_node_list**\ (\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_get_node_list>`

Повертає список ключів у словнику.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_get_node_position:

.. rst-class:: classref-method

:ref:`Vector2<class_Vector2>` **get_node_position**\ (\ id\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_get_node_position>`

Повертає позицію зазначеного вузла в межах графіка шнека.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_get_output_port_name:

.. rst-class:: classref-method

:ref:`String<class_String>` **get_output_port_name**\ (\ id\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_get_output_port_name>`

Повертає тип вихідного порту з заданим ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_get_output_port_type:

.. rst-class:: classref-method

:ref:`PortType<enum_VisualShaderNode_PortType>` **get_output_port_type**\ (\ id\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_get_output_port_type>`

Повертає тип вихідного порту з заданим ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_get_valid_node_id:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_valid_node_id**\ (\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_get_valid_node_id>`

Повертає наступний ідентифікатор вузла, який може бути доданий до графа шейра.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_insert_input_port:

.. rst-class:: classref-method

:ref:`String<class_String>` **insert_input_port**\ (\ id\: :ref:`int<class_int>`, type\: :ref:`PortType<enum_VisualShaderNode_PortType>`, name\: :ref:`String<class_String>`\ ) :ref:`🔗<class_VisualShaderGroup_method_insert_input_port>`

Вставляє вхідний порт із заданим ``id``, указаними ``type`` і ``name``.

Повертає перевірену назву порту, яка може відрізнятися від ``name``, якщо порт із такою назвою вже існує. Назви портів мають бути унікальними серед усіх вхідних і вихідних портів.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_insert_output_port:

.. rst-class:: classref-method

:ref:`String<class_String>` **insert_output_port**\ (\ id\: :ref:`int<class_int>`, type\: :ref:`PortType<enum_VisualShaderNode_PortType>`, name\: :ref:`String<class_String>`\ ) :ref:`🔗<class_VisualShaderGroup_method_insert_output_port>`

Вставляє вихідний порт із заданим ``id``, указаними ``type`` і ``name``.

Повертає перевірену назву порту, яка може відрізнятися від ``name``, якщо порт із такою назвою вже існує. Назви портів мають бути унікальними серед усіх вхідних і вихідних портів.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_is_node_connection:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **is_node_connection**\ (\ from_node\: :ref:`int<class_int>`, from_port\: :ref:`int<class_int>`, to_node\: :ref:`int<class_int>`, to_port\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_VisualShaderGroup_method_is_node_connection>`

Повертає ``true``, якщо вказаний вузол і підключення порту існують.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_move_input_port:

.. rst-class:: classref-method

|void| **move_input_port**\ (\ from\: :ref:`int<class_int>`, to\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_move_input_port>`

Переміщує вхідний порт з індексу ``from`` на індекс ``to``. З’єднання від вхідних вузлів усередині групи буде відповідно оновлено.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_move_output_port:

.. rst-class:: classref-method

|void| **move_output_port**\ (\ from\: :ref:`int<class_int>`, to\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_move_output_port>`

Переміщує вихідний порт з індексу ``from`` на індекс ``to``. З’єднання з вихідними вузлами всередині групи буде відповідно оновлено.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_remove_input_port:

.. rst-class:: classref-method

|void| **remove_input_port**\ (\ id\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_remove_input_port>`

Видаліть пункт в індексі ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_remove_node:

.. rst-class:: classref-method

|void| **remove_node**\ (\ id\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_remove_node>`

Видаліть зазначений вузол з тіні.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_remove_output_port:

.. rst-class:: classref-method

|void| **remove_output_port**\ (\ id\: :ref:`int<class_int>`\ ) :ref:`🔗<class_VisualShaderGroup_method_remove_output_port>`

Видаляє вихідний порт із заданим ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_replace_node:

.. rst-class:: classref-method

|void| **replace_node**\ (\ id\: :ref:`int<class_int>`, new_class\: :ref:`StringName<class_StringName>`\ ) :ref:`🔗<class_VisualShaderGroup_method_replace_node>`

Замінює зазначений вузол з вершиною нового типу класу.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_set_input_port_name:

.. rst-class:: classref-method

|void| **set_input_port_name**\ (\ id\: :ref:`int<class_int>`, name\: :ref:`String<class_String>`\ ) :ref:`🔗<class_VisualShaderGroup_method_set_input_port_name>`

Повертає тип вхідного порту з заданим ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_set_input_port_type:

.. rst-class:: classref-method

|void| **set_input_port_type**\ (\ id\: :ref:`int<class_int>`, type\: :ref:`PortType<enum_VisualShaderNode_PortType>`\ ) :ref:`🔗<class_VisualShaderGroup_method_set_input_port_type>`

Повертає тип вхідного порту з заданим ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_set_node_position:

.. rst-class:: classref-method

|void| **set_node_position**\ (\ id\: :ref:`int<class_int>`, position\: :ref:`Vector2<class_Vector2>`\ ) :ref:`🔗<class_VisualShaderGroup_method_set_node_position>`

Встановлює положення зазначеного вузла.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_set_output_port_name:

.. rst-class:: classref-method

|void| **set_output_port_name**\ (\ id\: :ref:`int<class_int>`, name\: :ref:`String<class_String>`\ ) :ref:`🔗<class_VisualShaderGroup_method_set_output_port_name>`

Повертає тип вихідного порту з заданим ``id``.

.. rst-class:: classref-item-separator

----

.. _class_VisualShaderGroup_method_set_output_port_type:

.. rst-class:: classref-method

|void| **set_output_port_type**\ (\ id\: :ref:`int<class_int>`, type\: :ref:`PortType<enum_VisualShaderNode_PortType>`\ ) :ref:`🔗<class_VisualShaderGroup_method_set_output_port_type>`

Повертає тип вихідного порту з заданим ``id``.

.. |virtual| replace:: :abbr:`virtual (Зазвичай, цей метод перевизначається користувачем, щоб він мав вплив.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Цей метод не має побічних ефектів. Не змінює ніяку змінну екземпляра об'єкта.)`
.. |vararg| replace:: :abbr:`vararg (Цей метод приймає будь-яке число аргументів після описаних тут.)`
.. |constructor| replace:: :abbr:`constructor (Цей метод використовується для побудови типів.)`
.. |static| replace:: :abbr:`static (Цей метод не потребує екземпляра для виклику, його можна викликати безпосередньо за допомогою назви класу.)`
.. |operator| replace:: :abbr:`operator (Цей метод описує дійсний оператор для взаємодії з цим типом як з лівим операндом.)`
.. |bitfield| replace:: :abbr:`BitField (Це значення є цілим числом, складеним у вигляді бітової маски з наступних прапорів.)`
.. |void| replace:: :abbr:`void (Значення не повертається.)`
