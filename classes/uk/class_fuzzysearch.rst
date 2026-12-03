:github_url: hide

.. _class_FuzzySearch:

FuzzySearch
===========

**Експериментальний:** The available options and handling of results may change in the future.

**Успадковує:** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Надає можливості нечіткого пошуку та зіставлення рядків.

.. rst-class:: classref-introduction-group

Опис
--------

Алгоритм нечіткого пошуку призначений для знаходження цільових рядків, які переважно відповідають рядку запиту, допускаючи розриви, друкарські помилки та збіги в іншому порядку.


.. tabs::

 .. code-tab:: gdscript

    var items := ["Potion of Healing", "Greater Health Potion", "Poison Vial"]
    var fuzzy := FuzzySearch.new()

    for result in fuzzy.search_all("health potion", items):
        # Виводить "Greater Health Potion", "Potion of Healing"
        print(result.target)

 .. code-tab:: csharp

    string[] items = ["Potion of Healing", "Greater Health Potion", "Poison Vial"];
    FuzzySearch fuzzy = new();

    foreach (var result in fuzzy.SearchAll("health potion", items))
    {
        // Виводить "Greater Health Potion", "Potion of Healing"
        GD.Print(result.Target);
    }



.. rst-class:: classref-reftable-group

Властивості
----------------------

.. table::
   :widths: auto

   +---------------------------+------------------------------------------------------------------------+-----------+
   | :ref:`bool<class_bool>`   | :ref:`case_sensitive<class_FuzzySearch_property_case_sensitive>`       | ``false`` |
   +---------------------------+------------------------------------------------------------------------+-----------+
   | :ref:`float<class_float>` | :ref:`filter_cutoff<class_FuzzySearch_property_filter_cutoff>`         | ``30.0``  |
   +---------------------------+------------------------------------------------------------------------+-----------+
   | :ref:`float<class_float>` | :ref:`filter_factor<class_FuzzySearch_property_filter_factor>`         | ``0.1``   |
   +---------------------------+------------------------------------------------------------------------+-----------+
   | :ref:`bool<class_bool>`   | :ref:`filter_low_scores<class_FuzzySearch_property_filter_low_scores>` | ``true``  |
   +---------------------------+------------------------------------------------------------------------+-----------+
   | :ref:`int<class_int>`     | :ref:`max_misses<class_FuzzySearch_property_max_misses>`               | ``2``     |
   +---------------------------+------------------------------------------------------------------------+-----------+
   | :ref:`int<class_int>`     | :ref:`max_results<class_FuzzySearch_property_max_results>`             | ``100``   |
   +---------------------------+------------------------------------------------------------------------+-----------+
   | :ref:`int<class_int>`     | :ref:`start_offset<class_FuzzySearch_property_start_offset>`           | ``0``     |
   +---------------------------+------------------------------------------------------------------------+-----------+
   | :ref:`bool<class_bool>`   | :ref:`use_exact_tokens<class_FuzzySearch_property_use_exact_tokens>`   | ``false`` |
   +---------------------------+------------------------------------------------------------------------+-----------+

.. rst-class:: classref-reftable-group

Методи
------------

.. table::
   :widths: auto

   +------------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`FuzzySearchMatch<class_FuzzySearchMatch>`                              | :ref:`search<class_FuzzySearch_method_search>`\ (\ query\: :ref:`String<class_String>`, target\: :ref:`String<class_String>`\ ) |const|                                |
   +------------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Array<class_Array>`\[:ref:`FuzzySearchMatch<class_FuzzySearchMatch>`\] | :ref:`search_all<class_FuzzySearch_method_search_all>`\ (\ query\: :ref:`String<class_String>`, targets\: :ref:`PackedStringArray<class_PackedStringArray>`\ ) |const| |
   +------------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи властивостей
------------------------------------

.. _class_FuzzySearch_property_case_sensitive:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **case_sensitive** = ``false`` :ref:`🔗<class_FuzzySearch_property_case_sensitive>`

.. rst-class:: classref-property-setget

- |void| **set_case_sensitive**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_case_sensitive**\ (\ )

Чи має регістр символів запиту збігатися точно.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_filter_cutoff:

.. rst-class:: classref-property

:ref:`float<class_float>` **filter_cutoff** = ``30.0`` :ref:`🔗<class_FuzzySearch_property_filter_cutoff>`

.. rst-class:: classref-property-setget

- |void| **set_filter_cutoff**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_filter_cutoff**\ (\ )

Мінімальна оцінка для фільтрування результатів, які повертає :ref:`search_all()<class_FuzzySearch_method_search_all>`.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_filter_factor:

.. rst-class:: classref-property

:ref:`float<class_float>` **filter_factor** = ``0.1`` :ref:`🔗<class_FuzzySearch_property_filter_factor>`

.. rst-class:: classref-property-setget

- |void| **set_filter_factor**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_filter_factor**\ (\ )

Повертає максимальну частку руху, що може відбуватися без зіткнення, між ``0`` і ``1``.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_filter_low_scores:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filter_low_scores** = ``true`` :ref:`🔗<class_FuzzySearch_property_filter_low_scores>`

.. rst-class:: classref-property-setget

- |void| **set_filter_low_scores**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_filter_low_scores**\ (\ )

Якщо ``true``, збіги нижчої якості не повертаються методом :ref:`search_all()<class_FuzzySearch_method_search_all>`. Типову поведінку фільтра налаштовано так, щоб зберігати точні збіги й відкидати збіги зі значними розривами. Установлення ``false`` потенційно може покращити результати під час пошуку серед невеликої кількості елементів.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_max_misses:

.. rst-class:: classref-property

:ref:`int<class_int>` **max_misses** = ``2`` :ref:`🔗<class_FuzzySearch_property_max_misses>`

.. rst-class:: classref-property-setget

- |void| **set_max_misses**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_max_misses**\ (\ )

Максимальна кількість незбіглих символів у запиті, після якої ціль пропускається як така, що не збігається. Цей параметр ігнорується, якщо :ref:`use_exact_tokens<class_FuzzySearch_property_use_exact_tokens>` має значення ``true``.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_max_results:

.. rst-class:: classref-property

:ref:`int<class_int>` **max_results** = ``100`` :ref:`🔗<class_FuzzySearch_property_max_results>`

.. rst-class:: classref-property-setget

- |void| **set_max_results**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_max_results**\ (\ )

Максимальна кількість результатів, які може повернути :ref:`search_all()<class_FuzzySearch_method_search_all>`.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_start_offset:

.. rst-class:: classref-property

:ref:`int<class_int>` **start_offset** = ``0`` :ref:`🔗<class_FuzzySearch_property_start_offset>`

.. rst-class:: classref-property-setget

- |void| **set_start_offset**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_start_offset**\ (\ )

Кількість початкових символів, які слід пропустити під час зіставлення. Наприклад, це можна використати для пропуску спільного префікса на кшталт ``res://``.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_use_exact_tokens:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **use_exact_tokens** = ``false`` :ref:`🔗<class_FuzzySearch_property_use_exact_tokens>`

.. rst-class:: classref-property-setget

- |void| **set_use_exact_tokens**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_use_exact_tokens**\ (\ )

Якщо ``true``, повертаються лише цілі, що містять кожен токен як підрядок без перекриття. Пропуски й пропущені символи не вважаються дійсними збігами, але :ref:`case_sensitive<class_FuzzySearch_property_case_sensitive>` усе ще враховується.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи методів
--------------------------

.. _class_FuzzySearch_method_search:

.. rst-class:: classref-method

:ref:`FuzzySearchMatch<class_FuzzySearchMatch>` **search**\ (\ query\: :ref:`String<class_String>`, target\: :ref:`String<class_String>`\ ) |const| :ref:`🔗<class_FuzzySearch_method_search>`

Шукає ``query`` у ``target``, повертаючи екземпляр :ref:`FuzzySearchMatch<class_FuzzySearchMatch>` у разі успіху або ``null`` в іншому випадку.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_method_search_all:

.. rst-class:: classref-method

:ref:`Array<class_Array>`\[:ref:`FuzzySearchMatch<class_FuzzySearchMatch>`\] **search_all**\ (\ query\: :ref:`String<class_String>`, targets\: :ref:`PackedStringArray<class_PackedStringArray>`\ ) |const| :ref:`🔗<class_FuzzySearch_method_search_all>`

Шукає ``query`` в усіх ``targets`` і повертає до :ref:`max_results<class_FuzzySearch_property_max_results>` значень із найвищими оцінками. Результати сортуються за оцінкою у спадному порядку. Результати низької якості вилучаються, якщо :ref:`filter_low_scores<class_FuzzySearch_property_filter_low_scores>` має значення ``true``.

.. |virtual| replace:: :abbr:`virtual (Зазвичай, цей метод перевизначається користувачем, щоб він мав вплив.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Цей метод не має побічних ефектів. Не змінює ніяку змінну екземпляра об'єкта.)`
.. |vararg| replace:: :abbr:`vararg (Цей метод приймає будь-яке число аргументів після описаних тут.)`
.. |constructor| replace:: :abbr:`constructor (Цей метод використовується для побудови типів.)`
.. |static| replace:: :abbr:`static (Цей метод не потребує екземпляра для виклику, його можна викликати безпосередньо за допомогою назви класу.)`
.. |operator| replace:: :abbr:`operator (Цей метод описує дійсний оператор для взаємодії з цим типом як з лівим операндом.)`
.. |bitfield| replace:: :abbr:`BitField (Це значення є цілим числом, складеним у вигляді бітової маски з наступних прапорів.)`
.. |void| replace:: :abbr:`void (Значення не повертається.)`
