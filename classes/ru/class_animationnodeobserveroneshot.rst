:github_url: hide

.. _class_AnimationNodeObserverOneShot:

AnimationNodeObserverOneShot
============================

**Экспериментальное:** This class may be changed or removed in future versions.

**Наследует:** :ref:`AnimationNodeObserver<class_AnimationNodeObserver>` **<** :ref:`Resource<class_Resource>` **<** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Наблюдатель за событиями от экземпляров :ref:`AnimationNodeOneShot<class_AnimationNodeOneShot>`.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Сигналы
--------------

.. _class_AnimationNodeObserverOneShot_signal_fade_in_finished:

.. rst-class:: classref-signal

**fade_in_finished**\ (\ ) :ref:`🔗<class_AnimationNodeObserverOneShot_signal_fade_in_finished>`

Излучается по завершении плавного появления (fade-in) однократного звукового сигнала. Генерируется только в том случае, если длительность плавного появления больше нуля.

.. rst-class:: classref-item-separator

----

.. _class_AnimationNodeObserverOneShot_signal_fade_out_started:

.. rst-class:: classref-signal

**fade_out_started**\ (\ ) :ref:`🔗<class_AnimationNodeObserverOneShot_signal_fade_out_started>`

Излучается в момент начала затухания однократного звукового сигнала. Генерируется только в том случае, если время затухания больше нуля.

.. rst-class:: classref-item-separator

----

.. _class_AnimationNodeObserverOneShot_signal_finished:

.. rst-class:: classref-signal

**finished**\ (\ ) :ref:`🔗<class_AnimationNodeObserverOneShot_signal_finished>`

Излучается по завершении однократного действия.

.. rst-class:: classref-item-separator

----

.. _class_AnimationNodeObserverOneShot_signal_started:

.. rst-class:: classref-signal

**started**\ (\ ) :ref:`🔗<class_AnimationNodeObserverOneShot_signal_started>`

Излучается при запуске однократного действия.

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
