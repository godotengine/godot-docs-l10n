:github_url: hide

.. _class_FuzzySearch:

FuzzySearch
===========

**Экспериментальное:** The available options and handling of results may change in the future.

**Наследует:** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Обеспечивает возможности нечеткого поиска и сопоставления строк.

.. rst-class:: classref-introduction-group

Описание
----------------

Алгоритм нечеткого поиска предназначен для нахождения целевых строк, которые в значительной степени соответствуют поисковому запросу, при этом допуская наличие пропусков, опечаток и нарушение порядка следования элементов.


.. tabs::

 .. code-tab:: gdscript

    var items := ["Potion of Healing", "Greater Health Potion", "Poison Vial"]
    var fuzzy := FuzzySearch.new()

    for result in fuzzy.search_all("health potion", items):
        # Выводит "Greater Health Potion", "Potion of Healing"
        print(result.target)

 .. code-tab:: csharp

    string[] items = ["Potion of Healing", "Greater Health Potion", "Poison Vial"];
    FuzzySearch fuzzy = new();

    foreach (var result in fuzzy.SearchAll("health potion", items))
    {
        // Выводит "Greater Health Potion", "Potion of Healing"
        GD.Print(result.Target);
    }



.. rst-class:: classref-reftable-group

Свойства
----------------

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

Методы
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

Описания свойств
--------------------------------

.. _class_FuzzySearch_property_case_sensitive:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **case_sensitive** = ``false`` :ref:`🔗<class_FuzzySearch_property_case_sensitive>`

.. rst-class:: classref-property-setget

- |void| **set_case_sensitive**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_case_sensitive**\ (\ )

Должен ли регистр символов в запросе точно совпадать или нет.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_filter_cutoff:

.. rst-class:: classref-property

:ref:`float<class_float>` **filter_cutoff** = ``30.0`` :ref:`🔗<class_FuzzySearch_property_filter_cutoff>`

.. rst-class:: classref-property-setget

- |void| **set_filter_cutoff**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_filter_cutoff**\ (\ )

Минимальный балл для фильтрации результатов, возвращаемых методом :ref:`search_all()<class_FuzzySearch_method_search_all>`.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_filter_factor:

.. rst-class:: classref-property

:ref:`float<class_float>` **filter_factor** = ``0.1`` :ref:`🔗<class_FuzzySearch_property_filter_factor>`

.. rst-class:: classref-property-setget

- |void| **set_filter_factor**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_filter_factor**\ (\ )

Смещает пороговое значение фильтрации в сторону между средним и максимальным показателями. Значение должно находиться в диапазоне от ``0`` до ``1``.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_filter_low_scores:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filter_low_scores** = ``true`` :ref:`🔗<class_FuzzySearch_property_filter_low_scores>`

.. rst-class:: classref-property-setget

- |void| **set_filter_low_scores**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_filter_low_scores**\ (\ )

Если задано значение ``true``, метод :ref:`search_all()<class_FuzzySearch_method_search_all>` не возвращает результаты с более низким качеством соответствия. По умолчанию фильтрация настроена так, чтобы сохранять точные совпадения и отсеивать варианты, в которых исходная последовательность сильно фрагментирована. Установка значения ``false`` может улучшить результаты при поиске среди небольшого количества элементов.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_max_misses:

.. rst-class:: classref-property

:ref:`int<class_int>` **max_misses** = ``2`` :ref:`🔗<class_FuzzySearch_property_max_misses>`

.. rst-class:: classref-property-setget

- |void| **set_max_misses**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_max_misses**\ (\ )

Максимально допустимое количество несовпадающих символов в поисковом запросе, прежде чем целевой элемент будет признан неподходящим. Этот параметр игнорируется, если для :ref:`use_exact_tokens<class_FuzzySearch_property_use_exact_tokens>` задано значение ``true``.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_max_results:

.. rst-class:: classref-property

:ref:`int<class_int>` **max_results** = ``100`` :ref:`🔗<class_FuzzySearch_property_max_results>`

.. rst-class:: classref-property-setget

- |void| **set_max_results**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_max_results**\ (\ )

Максимальное количество результатов, которое может быть возвращено методом :ref:`search_all()<class_FuzzySearch_method_search_all>`.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_start_offset:

.. rst-class:: classref-property

:ref:`int<class_int>` **start_offset** = ``0`` :ref:`🔗<class_FuzzySearch_property_start_offset>`

.. rst-class:: classref-property-setget

- |void| **set_start_offset**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_start_offset**\ (\ )

Количество начальных символов, которые следует исключить из сопоставления. Например, это можно использовать для пропуска общего префикса, такого как ``res://``.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_property_use_exact_tokens:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **use_exact_tokens** = ``false`` :ref:`🔗<class_FuzzySearch_property_use_exact_tokens>`

.. rst-class:: classref-property-setget

- |void| **set_use_exact_tokens**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_use_exact_tokens**\ (\ )

Если задано значение ``true``, возвращаются только те цели, которые содержат каждый токен в виде неперекрывающейся подстроки. Пропуски или отсутствие отдельных символов не считаются допустимыми совпадениями; при этом параметр :ref:`case_sensitive<class_FuzzySearch_property_case_sensitive>` по-прежнему учитывается.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания метода
------------------------------

.. _class_FuzzySearch_method_search:

.. rst-class:: classref-method

:ref:`FuzzySearchMatch<class_FuzzySearchMatch>` **search**\ (\ query\: :ref:`String<class_String>`, target\: :ref:`String<class_String>`\ ) |const| :ref:`🔗<class_FuzzySearch_method_search>`

Выполняет поиск ``query`` в ``target``; в случае успеха возвращает экземпляр :ref:`FuzzySearchMatch<class_FuzzySearchMatch>`, в противном случае — ``null``.

.. rst-class:: classref-item-separator

----

.. _class_FuzzySearch_method_search_all:

.. rst-class:: classref-method

:ref:`Array<class_Array>`\[:ref:`FuzzySearchMatch<class_FuzzySearchMatch>`\] **search_all**\ (\ query\: :ref:`String<class_String>`, targets\: :ref:`PackedStringArray<class_PackedStringArray>`\ ) |const| :ref:`🔗<class_FuzzySearch_method_search_all>`

Выполняет поиск ``query`` во всех ``targets`` и возвращает до :ref:`max_results<class_FuzzySearch_property_max_results>` наиболее релевантных результатов. Результаты отсортированы по оценке в порядке убывания. Если параметр :ref:`filter_low_scores<class_FuzzySearch_property_filter_low_scores>` имеет значение ``true``, результаты низкого качества исключаются.

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
