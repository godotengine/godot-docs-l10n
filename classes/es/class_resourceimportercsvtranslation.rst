:github_url: hide

.. _class_ResourceImporterCSVTranslation:

ResourceImporterCSVTranslation
==============================

**Hereda:** :ref:`ResourceImporter<class_ResourceImporter>` **<** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Importa valores separados por comas como :ref:`Translation<class_Translation>`\ s.

.. rst-class:: classref-introduction-group

Descripción
----------------------

Los valores separados por comas (CSV) son un formato de almacenamiento de tablas en texto sin formato. La simplicidad de este formato facilita su edición en cualquier editor de texto o programa de hojas de cálculo. Por este motivo, es una opción habitual para la localización de videojuegos.

En el archivo CSV utilizado para la traducción, la primera columna contiene los identificadores de las cadenas y la primera fila sirve como encabezado. El encabezado de la primera columna puede tener cualquier valor. Los demás encabezados indican la configuración regional de cada columna. Se ignorarán las columnas cuyos encabezados comiencen por un guion bajo (\ ``_``).

\ **Ejemplo de archivo CSV:**\ 

.. code:: text

    keys,en,es,ja
    GREET,"Hello, friend!","¡Hola, amigo!",こんにちは。
    ASK,How are you?,¿Cómo estás?,元気ですか。
    BYE,Goodbye.,Adiós.,さようなら。
    QUOTE,"""Hello,"" said the man.","«Hola», dijo el hombre.",「こんにちは」男は言いました。

Aunque las claves de la primera columna suelen utilizar identificadores de cadena en mayúsculas, también es habitual utilizar directamente como claves las cadenas que aparecen en el juego. Para evitar ambigüedades entre cadenas, puedes utilizar una columna especial ``?context`` para especificar el contexto que se utilizará con :ref:`Object.tr()<class_Object_method_tr>`.

.. code:: text

    en,?context,fr,ja,zh
    Letter,Alphabet,Lettre,字母,字母
    Letter,Message,Courrier,手紙,信件

Para establecer la forma plural de una cadena que se utilizará con :ref:`Object.tr_n()<class_Object_method_tr_n>`, añade una columna especial ``?plural``. Después de establecer en esta columna la forma plural de la cadena original, puedes añadir filas adicionales para proporcionar traducciones de otras formas plurales. La primera columna y todas las columnas especiales de estas filas de formas plurales deben estar vacías.

Godot incluye reglas de pluralización integradas para algunos idiomas. También puedes personalizarlas mediante una fila especial ``?pluralrule``. Consulta `GNU gettext <https://www.gnu.org/software/gettext/manual/html_node/Plural-forms.html>`__ para ver ejemplos y obtener más información.

.. code:: text

    en,?plural,fr,ru,zh,_Comment
    ?pluralrule,,nplurals=2; plural=(n >= 2);,,,Personalizar la regla de pluralización para el francés
    There is %d apple,There are %d apples,Il y a %d pomme,Есть %d яблоко,那里有%d个苹果,
    ,,Il y a %d pommes,Есть %d яблока,,
    ,,,Есть %d яблок,,

.. rst-class:: classref-introduction-group

Tutoriales
--------------------

- :doc:`Importando traducciones <../tutorials/assets_pipeline/importing_translations>`

.. rst-class:: classref-reftable-group

Propiedades
----------------------

.. table::
   :widths: auto

   +-------------------------+---------------------------------------------------------------------------------------------------+-----------+
   | :ref:`int<class_int>`   | :ref:`compress<class_ResourceImporterCSVTranslation_property_compress>`                           | ``1``     |
   +-------------------------+---------------------------------------------------------------------------------------------------+-----------+
   | :ref:`int<class_int>`   | :ref:`delimiter<class_ResourceImporterCSVTranslation_property_delimiter>`                         | ``0``     |
   +-------------------------+---------------------------------------------------------------------------------------------------+-----------+
   | :ref:`bool<class_bool>` | :ref:`unescape_keys<class_ResourceImporterCSVTranslation_property_unescape_keys>`                 | ``false`` |
   +-------------------------+---------------------------------------------------------------------------------------------------+-----------+
   | :ref:`bool<class_bool>` | :ref:`unescape_translations<class_ResourceImporterCSVTranslation_property_unescape_translations>` | ``true``  |
   +-------------------------+---------------------------------------------------------------------------------------------------+-----------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de propiedades
--------------------------------------------------------

.. _class_ResourceImporterCSVTranslation_property_compress:

.. rst-class:: classref-property

:ref:`int<class_int>` **compress** = ``1`` :ref:`🔗<class_ResourceImporterCSVTranslation_property_compress>`

- **Disabled**: Creates a :ref:`Translation<class_Translation>`.

- **Auto**: Creates an :ref:`OptimizedTranslation<class_OptimizedTranslation>` when possible. This makes the resulting file smaller at the cost of a small CPU overhead. Falls back to :ref:`Translation<class_Translation>` for translations with context or plural forms.

.. rst-class:: classref-item-separator

----

.. _class_ResourceImporterCSVTranslation_property_delimiter:

.. rst-class:: classref-property

:ref:`int<class_int>` **delimiter** = ``0`` :ref:`🔗<class_ResourceImporterCSVTranslation_property_delimiter>`

El delimitador a usar en el archivo CSV. El valor por defecto coincide con la convención común de CSV. Los valores separados por tabuladores a veces se denominan archivos TSV.

.. rst-class:: classref-item-separator

----

.. _class_ResourceImporterCSVTranslation_property_unescape_keys:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **unescape_keys** = ``false`` :ref:`🔗<class_ResourceImporterCSVTranslation_property_unescape_keys>`

If ``true``, message keys in the CSV file are unescaped using :ref:`String.c_unescape()<class_String_method_c_unescape>` during the import process.

.. rst-class:: classref-item-separator

----

.. _class_ResourceImporterCSVTranslation_property_unescape_translations:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **unescape_translations** = ``true`` :ref:`🔗<class_ResourceImporterCSVTranslation_property_unescape_translations>`

If ``true``, message translations in the CSV file are unescaped using :ref:`String.c_unescape()<class_String_method_c_unescape>` during the import process.

.. |virtual| replace:: :abbr:`virtual (Normalmente, este método debería ser sobreescrito por el usuario para que tenga algún efecto.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Este método no tiene efectos secundarios. No modifica ninguna de las variables miembro de la instancia.)`
.. |vararg| replace:: :abbr:`vararg (Este método permite agregar cualquier número de argumentos después de los descritos aquí.)`
.. |constructor| replace:: :abbr:`constructor (Este método se utiliza para construir un tipo.)`
.. |static| replace:: :abbr:`static (Este método no necesita una instancia para ser llamado, por lo que puede llamarse directamente utilizando el nombre de la clase.)`
.. |operator| replace:: :abbr:`operator (Este método describe un operador válido para usar con este tipo como operando izquierdo.)`
.. |bitfield| replace:: :abbr:`BitField (Este valor es un entero compuesto como una máscara de bits de las siguientes banderas.)`
.. |void| replace:: :abbr:`void (Sin valor de retorno.)`
