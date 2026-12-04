# Первый этап исправлений Klipper

2026-12-04. Владелец хочет начать с Klipper. Предложенные изменения, пока не применены.

- Восстановить загрузку default mesh через delayed_gcode initial_duration: 1 / BED_MESH_PROFILE LOAD=default; при аудите стартового G-code обеспечить явную загрузку после homing, если не выполняется новая калибровка. Проверить текущую версию и фактическую активность mesh: BED_MESH_OUTPUT. Новая калибровка применяется сразу; SAVE_CONFIG сохраняет профиль и перезапускает Klipper. Не считать отсутствие загрузки доказанным без проверки G-code.
- max_extrude_cross_section 50 -> штатные 0.64 мм², после проверки purge и макросов. Не является лимитом объёмного расхода.
- safe_z_home 250,230 -> 142,151 для предполагаемого центра 110,110 с offsets -32,-41; проверить фактическую геометрию, затем проверить первый слой и переснять mesh.
- bed_mesh speed 500 -> 200, fade_end 3 -> 10, fade_start 1 и fade_target 0 пока оставить; probe_count 6x6 оставить. samples 1 -> 3, median, tolerance .025, retries 3 как предварительные значения; проверить PROBE_ACCURACY. Не изменять одновременно без возможности отката.
- Удалить повтор exclude_object после проверки include. Получить fluidd.cfg и mainsail.cfg перед объединением макросов PAUSE/RESUME/CANCEL_PRINT. Отключить автоматический RESUME при вставке филамента, оставить текущий runout_gcode PAUSE до проверки. Проверить поведение при холодном экструдере, повторной паузе, состояние G90/G91/M82/M83 и скорости.
- CPU max60 не повышать без идентификации CPU и температуры под нагрузкой. PID, rotation_distance, shaper, PA, ретракт, ограничения движения и нагрева оставить без изменений.
- Перед применением сохранить исходный printer.cfg вместе с include и SAVE_CONFIG, проверить отсутствие активной печати. Не деплоить автоматически. Проверки после RESTART: ready, mesh, homing, первый слой, pause/resume/cancel и runout. Ссылки: https://www.klipper3d.org/Config_Changes.html ; https://www.klipper3d.org/Bed_Mesh.html ; https://www.klipper3d.org/Config_Reference.html .
