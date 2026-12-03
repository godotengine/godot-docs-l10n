:github_url: hide

.. _class_TextureStreaming:

TextureStreaming
================

**Экспериментальное:** This class may be changed or removed in future versions.

**Наследует:** :ref:`Object<class_Object>`

Управляет динамической потоковой передачей мип-уровней текстур для оптимизации использования видеопамяти (VRAM).

.. rst-class:: classref-introduction-group

Описание
----------------

Синглтон TextureStreaming управляет динамической загрузкой и выгрузкой мип-уровней (mipmap levels) текстур в зависимости от того, что отображается в текущем кадре. Это позволяет проектам, содержащим большое количество текстур высокого разрешения, существенно сократить использование видеопамяти (VRAM), сохраняя при этом визуальное качество видимых объектов.

Механизм потоковой передачи текстур (texture streaming) работает на основе анализа обратной связи от шейдеров (shader feedback), что позволяет определить, какие текстуры используются в данный момент и в каком разрешении они отображаются. Мип-уровни высокого разрешения для текстур, находящихся далеко от камеры или скрытых из виду, выгружаются из памяти, в то время как текстуры, расположенные близко к камере, загружаются в более высоком разрешении.

Система включает функцию ограничения объема памяти (memory budget), которая автоматически регулирует разрешение текстур, чтобы их общий объем не превышал заданный лимит видеопамяти. При превышении этого лимита система расставляет приоритеты для текстур, основываясь на том, как давно они использовались и какую площадь экрана занимают.

\ **Примечание:** Для использования этой функции необходимо включить потоковую передачу текстур в настройках проекта (:ref:`ProjectSettings.rendering/textures/streaming/enabled<class_ProjectSettings_property_rendering/textures/streaming/enabled>`), а сами текстуры должны быть импортированы с поддержкой данной технологии.

.. rst-class:: classref-reftable-group

Свойства
----------------

.. table::
   :widths: auto

   +-----------------------+---------------------------------------------------------------------------------------------+----------------+
   | :ref:`int<class_int>` | :ref:`max_lod_override<class_TextureStreaming_property_max_lod_override>`                   | ``-1``         |
   +-----------------------+---------------------------------------------------------------------------------------------+----------------+
   | :ref:`int<class_int>` | :ref:`memory_budget_mb_override<class_TextureStreaming_property_memory_budget_mb_override>` | ``4294967295`` |
   +-----------------------+---------------------------------------------------------------------------------------------+----------------+
   | :ref:`int<class_int>` | :ref:`min_lod_override<class_TextureStreaming_property_min_lod_override>`                   | ``-1``         |
   +-----------------------+---------------------------------------------------------------------------------------------+----------------+

.. rst-class:: classref-reftable-group

Методы
------------

.. table::
   :widths: auto

   +-----------------------+-------------------------------------------------------------------------------------------------------+
   | |void|                | :ref:`flush_texture_streaming<class_TextureStreaming_method_flush_texture_streaming>`\ (\ )           |
   +-----------------------+-------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>` | :ref:`get_memory_budget_bytes_used<class_TextureStreaming_method_get_memory_budget_bytes_used>`\ (\ ) |
   +-----------------------+-------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Сигналы
--------------

.. _class_TextureStreaming_signal_flush_completed:

.. rst-class:: classref-signal

**flush_completed**\ (\ ) :ref:`🔗<class_TextureStreaming_signal_flush_completed>`

Испускается по завершении операции сброса (flush) потоковой передачи текстур — после того, как был вызван метод :ref:`flush_texture_streaming()<class_TextureStreaming_method_flush_texture_streaming>` и все управляемые текстуры достигли своих целевых разрешений.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания свойств
--------------------------------

.. _class_TextureStreaming_property_max_lod_override:

.. rst-class:: classref-property

:ref:`int<class_int>` **max_lod_override** = ``-1`` :ref:`🔗<class_TextureStreaming_property_max_lod_override>`

.. rst-class:: classref-property-setget

- |void| **set_max_lod_override**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_max_lod_override**\ (\ )

Переопределяет максимальный уровень детализации (LOD, или уровень мип-карты), который может быть загружен для потоковых текстур во время выполнения. Более низкие значения позволяют использовать текстуры с более высоким разрешением. Допустимые значения — от ``0`` (полное разрешение) до ``13`` (минимальное разрешение). Значения вне этого диапазона отменяют переопределение, после чего используется значение по умолчанию из :ref:`ProjectSettings.rendering/textures/streaming/max_lod<class_ProjectSettings_property_rendering/textures/streaming/max_lod>`; если переопределение не задано, свойство возвращает ``-1``.

.. rst-class:: classref-item-separator

----

.. _class_TextureStreaming_property_memory_budget_mb_override:

.. rst-class:: classref-property

:ref:`int<class_int>` **memory_budget_mb_override** = ``4294967295`` :ref:`🔗<class_TextureStreaming_property_memory_budget_mb_override>`

.. rst-class:: classref-property-setget

- |void| **set_memory_budget_mb_override**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_memory_budget_mb_override**\ (\ )

Переопределяет лимит памяти для потоковых текстур во время выполнения (в мегабайтах). При превышении этого лимита система снижает разрешение текстур, чтобы уложиться в заданный объем. Значение ``UINT32_MAX`` (\ ``4294967295`` — максимальное 32-битное целое число без знака) отключает переопределение, после чего используется значение по умолчанию из :ref:`ProjectSettings.rendering/textures/streaming/memory_budget_mb<class_ProjectSettings_property_rendering/textures/streaming/memory_budget_mb>`.

.. rst-class:: classref-item-separator

----

.. _class_TextureStreaming_property_min_lod_override:

.. rst-class:: classref-property

:ref:`int<class_int>` **min_lod_override** = ``-1`` :ref:`🔗<class_TextureStreaming_property_min_lod_override>`

.. rst-class:: classref-property-setget

- |void| **set_min_lod_override**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_min_lod_override**\ (\ )

Переопределяет минимальный уровень детализации (LOD, или уровень мип-карты), с которого текстуры начинают загружаться. Более высокие значения приводят к более низкому начальному разрешению. Допустимые значения — от ``0`` (полное разрешение) до ``13`` (минимальное разрешение). Значения вне этого диапазона отменяют переопределение, и система начинает использовать значение по умолчанию из :ref:`ProjectSettings.rendering/textures/streaming/min_lod<class_ProjectSettings_property_rendering/textures/streaming/min_lod>`; если переопределение не задано, свойство возвращает ``-1``.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания метода
------------------------------

.. _class_TextureStreaming_method_flush_texture_streaming:

.. rst-class:: classref-method

|void| **flush_texture_streaming**\ (\ ) :ref:`🔗<class_TextureStreaming_method_flush_texture_streaming>`

Принудительно завершает все текущие операции потоковой передачи текстур, минуя стандартный процесс постепенного перехода и ограничения операций ввода-вывода. Это приводит к немедленной загрузке или выгрузке уровней детализации (мип-уровней) для достижения целевого разрешения всех управляемых текстур, после чего отправляется сигнал :ref:`flush_completed<class_TextureStreaming_signal_flush_completed>`. Данная функция полезна во время экранов загрузки или при телепортации игрока: она гарантирует, что все текстуры будут иметь оптимальное разрешение, исключая заметные визуальные переходы.

.. rst-class:: classref-item-separator

----

.. _class_TextureStreaming_method_get_memory_budget_bytes_used:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_memory_budget_bytes_used**\ (\ ) :ref:`🔗<class_TextureStreaming_method_get_memory_budget_bytes_used>`

Возвращает текущее использование видеопамяти (VRAM) потоковых текстур в байтах. Это представляет собой общий объем памяти, занимаемый всеми потоковыми текстурами на уровнях мипмапов, загруженных в данный момент.

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
