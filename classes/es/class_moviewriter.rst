:github_url: hide

.. _class_MovieWriter:

MovieWriter
===========

**Hereda:** :ref:`Object<class_Object>`

Abstract class for non-real-time video recording encoders.

.. rst-class:: classref-introduction-group

Descripción
----------------------

Godot puede grabar vídeos mediante una simulación que no se ejecuta en tiempo real. Al igual que el :doc:`argumento de línea de comandos <../tutorials/editor/command_line_tutorial>` ``--fixed-fps``, esto fuerza a que el valor de ``delta`` notificado en las funciones :ref:`Node._process()<class_Node_private_method__process>` sea idéntico en todos los fotogramas, independientemente del tiempo que realmente se tarde en renderizarlos. Esto permite grabar vídeos de alta calidad con una cadencia de fotogramas perfecta, independientemente de las capacidades de tu hardware.

Godot incluye 3 clases **MovieWriter** integradas:

- Contenedor OGV con Theora para vídeo y Vorbis para audio (extensión de archivo ``.ogv``). Compresión con pérdida, archivos de tamaño medio y codificación rápida. La calidad de la compresión con pérdida se puede ajustar modificando :ref:`ProjectSettings.editor/movie_writer/video_quality<class_ProjectSettings_property_editor/movie_writer/video_quality>` y :ref:`ProjectSettings.editor/movie_writer/ogv/audio_quality<class_ProjectSettings_property_editor/movie_writer/ogv/audio_quality>`. El archivo resultante se puede reproducir en Godot mediante :ref:`VideoStreamPlayer<class_VideoStreamPlayer>` y en la mayoría de los reproductores de vídeo, pero no en navegadores web, ya que no admiten Theora.

- Contenedor AVI con MJPEG para vídeo y audio sin comprimir (extensión de archivo ``.avi``). Compresión con pérdida, archivos de tamaño medio y codificación rápida. La calidad de la compresión con pérdida se puede ajustar modificando :ref:`ProjectSettings.editor/movie_writer/video_quality<class_ProjectSettings_property_editor/movie_writer/video_quality>`. El archivo resultante se puede reproducir en la mayoría de los reproductores de vídeo, pero debe convertirse a otro formato para visualizarlo en la web o reproducirlo en Godot mediante :ref:`VideoStreamPlayer<class_VideoStreamPlayer>`. MJPEG no admite transparencia. Actualmente, la salida AVI está limitada a archivos de un máximo de 4 GB.

- Secuencia de imágenes PNG para vídeo y WAV para audio (extensión de archivo ``.png``). Compresión sin pérdida, archivos de gran tamaño y codificación lenta. Está diseñada para codificarse en un archivo de vídeo con otra herramienta, como `FFmpeg <https://ffmpeg.org/>`__, después de la grabación. Actualmente, no se admite la transparencia, aunque la vista raíz esté configurada para ser transparente.

Si necesitas codificar en otro formato o enviar un flujo a través de software de terceros, puedes extender la clase **MovieWriter** para crear tus propios escritores de vídeo. Por lo general, esto debería hacerse mediante GDExtension por motivos de rendimiento.

\ **Uso en el editor:** Puedes especificar una ruta predeterminada para los archivos de vídeo en :ref:`ProjectSettings.editor/movie_writer/movie_file<class_ProjectSettings_property_editor/movie_writer/movie_file>`. Como alternativa, si vas a ejecutar escenas individuales, puedes añadir el metadato ``movie_file`` al nodo raíz para especificar la ruta del archivo de vídeo que se utilizará al grabar esa escena. Una vez establecida la ruta, haz clic en el icono de la cinta de vídeo situado en la esquina superior derecha del editor para activar el modo de creación de películas y, a continuación, ejecuta cualquier escena como de costumbre. El motor empezará a grabar en cuanto termine la pantalla de presentación y solo dejará de grabar cuando se cierre el motor. Vuelve a hacer clic en el icono de la cinta de vídeo para desactivar el modo de creación de películas. Ten en cuenta que activar o desactivar este modo no afecta a las instancias del proyecto que ya estén en ejecución.

\ **Nota:** MovieWriter está disponible tanto en el editor como en los proyectos exportados, pero *no* está diseñado para que los usuarios finales graben vídeos mientras juegan. Los jugadores que quieran grabar vídeos de sus partidas deberían instalar herramientas como `OBS Studio <https://obsproject.com/>`__ o `SimpleScreenRecorder <https://www.maartenbaert.be/simplescreenrecorder/>`__.

\ **Nota:** La compatibilidad con MJPEG (extensión de archivo ``.avi``) depende de que el módulo ``jpg`` esté habilitado durante la compilación (comportamiento predeterminado).

\ **Nota:** La compatibilidad con OGV (extensión de archivo ``.ogv``) depende de que el módulo ``theora`` esté habilitado durante la compilación (comportamiento predeterminado). La compresión Theora solo está disponible en las versiones binarias del editor.

.. rst-class:: classref-reftable-group

Métodos
--------------

.. table::
   :widths: auto

   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`_get_audio_mix_rate<class_MovieWriter_private_method__get_audio_mix_rate>`\ (\ ) |virtual| |required| |const|                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`SpeakerMode<enum_AudioServer_SpeakerMode>`  | :ref:`_get_audio_speaker_mode<class_MovieWriter_private_method__get_audio_speaker_mode>`\ (\ ) |virtual| |required| |const|                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PackedStringArray<class_PackedStringArray>` | :ref:`_get_supported_extensions<class_MovieWriter_private_method__get_supported_extensions>`\ (\ ) |virtual| |required| |const|                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`_handles_file<class_MovieWriter_private_method__handles_file>`\ (\ path\: :ref:`String<class_String>`\ ) |virtual| |required| |const|                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Error<enum_@GlobalScope_Error>`             | :ref:`_write_begin<class_MovieWriter_private_method__write_begin>`\ (\ movie_size\: :ref:`Vector2i<class_Vector2i>`, fps\: :ref:`int<class_int>`, base_path\: :ref:`String<class_String>`\ ) |virtual| |required| |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`_write_end<class_MovieWriter_private_method__write_end>`\ (\ ) |virtual| |required|                                                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Error<enum_@GlobalScope_Error>`             | :ref:`_write_frame<class_MovieWriter_private_method__write_frame>`\ (\ frame_image\: :ref:`Image<class_Image>`, audio_frame_block\: ``const int32_t*``\ ) |virtual| |required|                                    |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`add_writer<class_MovieWriter_method_add_writer>`\ (\ writer\: :ref:`MovieWriter<class_MovieWriter>`\ ) |static|                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de métodos
------------------------------------------------

.. _class_MovieWriter_private_method__get_audio_mix_rate:

.. rst-class:: classref-method

:ref:`int<class_int>` **_get_audio_mix_rate**\ (\ ) |virtual| |required| |const| :ref:`🔗<class_MovieWriter_private_method__get_audio_mix_rate>`

Called when the audio sample rate used for recording the audio is requested by the engine. The value returned must be specified in Hz. Defaults to 48000 Hz if :ref:`_get_audio_mix_rate()<class_MovieWriter_private_method__get_audio_mix_rate>` is not overridden.

.. rst-class:: classref-item-separator

----

.. _class_MovieWriter_private_method__get_audio_speaker_mode:

.. rst-class:: classref-method

:ref:`SpeakerMode<enum_AudioServer_SpeakerMode>` **_get_audio_speaker_mode**\ (\ ) |virtual| |required| |const| :ref:`🔗<class_MovieWriter_private_method__get_audio_speaker_mode>`

Called when the audio speaker mode used for recording the audio is requested by the engine. This can affect the number of output channels in the resulting audio file/stream. Defaults to :ref:`AudioServer.SPEAKER_MODE_STEREO<class_AudioServer_constant_SPEAKER_MODE_STEREO>` if :ref:`_get_audio_speaker_mode()<class_MovieWriter_private_method__get_audio_speaker_mode>` is not overridden.

.. rst-class:: classref-item-separator

----

.. _class_MovieWriter_private_method__get_supported_extensions:

.. rst-class:: classref-method

:ref:`PackedStringArray<class_PackedStringArray>` **_get_supported_extensions**\ (\ ) |virtual| |required| |const| :ref:`🔗<class_MovieWriter_private_method__get_supported_extensions>`

Devuelve la lista de extensiones de archivo admitidas para las películas generadas con este **MovieWriter**.

.. rst-class:: classref-item-separator

----

.. _class_MovieWriter_private_method__handles_file:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **_handles_file**\ (\ path\: :ref:`String<class_String>`\ ) |virtual| |required| |const| :ref:`🔗<class_MovieWriter_private_method__handles_file>`

Called when the engine determines whether this **MovieWriter** is able to handle the file at ``path``. Must return ``true`` if this **MovieWriter** is able to handle the given file path, ``false`` otherwise. Typically, :ref:`_handles_file()<class_MovieWriter_private_method__handles_file>` is overridden as follows to allow the user to record a file at any path with a given file extension:

::

    func _handles_file(path):
        # Allows specifying an output file with a `.mkv` file extension (case-insensitive),
        # either in the Project Settings or with the `--write-movie <path>` command line argument.
        return path.get_extension().to_lower() == "mkv"

.. rst-class:: classref-item-separator

----

.. _class_MovieWriter_private_method__write_begin:

.. rst-class:: classref-method

:ref:`Error<enum_@GlobalScope_Error>` **_write_begin**\ (\ movie_size\: :ref:`Vector2i<class_Vector2i>`, fps\: :ref:`int<class_int>`, base_path\: :ref:`String<class_String>`\ ) |virtual| |required| :ref:`🔗<class_MovieWriter_private_method__write_begin>`

Called once before the engine starts writing video and audio data. ``movie_size`` is the width and height of the video to save. ``fps`` is the number of frames per second specified in the project settings or using the ``--fixed-fps <fps>`` :doc:`command line argument <../tutorials/editor/command_line_tutorial>`.

.. rst-class:: classref-item-separator

----

.. _class_MovieWriter_private_method__write_end:

.. rst-class:: classref-method

|void| **_write_end**\ (\ ) |virtual| |required| :ref:`🔗<class_MovieWriter_private_method__write_end>`

Called when the engine finishes writing. This occurs when the engine quits by pressing the window manager's close button, or when :ref:`SceneTree.quit()<class_SceneTree_method_quit>` is called.

\ **Note:** Pressing :kbd:`Ctrl + C` on the terminal running the editor/project does *not* result in :ref:`_write_end()<class_MovieWriter_private_method__write_end>` being called.

.. rst-class:: classref-item-separator

----

.. _class_MovieWriter_private_method__write_frame:

.. rst-class:: classref-method

:ref:`Error<enum_@GlobalScope_Error>` **_write_frame**\ (\ frame_image\: :ref:`Image<class_Image>`, audio_frame_block\: ``const int32_t*``\ ) |virtual| |required| :ref:`🔗<class_MovieWriter_private_method__write_frame>`

Called at the end of every rendered frame. The ``frame_image`` and ``audio_frame_block`` function arguments should be written to.

.. rst-class:: classref-item-separator

----

.. _class_MovieWriter_method_add_writer:

.. rst-class:: classref-method

|void| **add_writer**\ (\ writer\: :ref:`MovieWriter<class_MovieWriter>`\ ) |static| :ref:`🔗<class_MovieWriter_method_add_writer>`

Adds a writer to be usable by the engine. The supported file extensions can be set by overriding :ref:`_handles_file()<class_MovieWriter_private_method__handles_file>`.

\ **Note:** :ref:`add_writer()<class_MovieWriter_method_add_writer>` must be called early enough in the engine initialization to work, as movie writing is designed to start at the same time as the rest of the engine.

.. |virtual| replace:: :abbr:`virtual (Normalmente, este método debería ser sobreescrito por el usuario para que tenga algún efecto.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Este método no tiene efectos secundarios. No modifica ninguna de las variables miembro de la instancia.)`
.. |vararg| replace:: :abbr:`vararg (Este método permite agregar cualquier número de argumentos después de los descritos aquí.)`
.. |constructor| replace:: :abbr:`constructor (Este método se utiliza para construir un tipo.)`
.. |static| replace:: :abbr:`static (Este método no necesita una instancia para ser llamado, por lo que puede llamarse directamente utilizando el nombre de la clase.)`
.. |operator| replace:: :abbr:`operator (Este método describe un operador válido para usar con este tipo como operando izquierdo.)`
.. |bitfield| replace:: :abbr:`BitField (Este valor es un entero compuesto como una máscara de bits de las siguientes banderas.)`
.. |void| replace:: :abbr:`void (Sin valor de retorno.)`
