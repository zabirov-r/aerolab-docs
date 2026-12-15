# Модели и чертежи стенда AeroLab / AeroLab стендінің модельдері мен сызбалары

Размеры в миллиметрах, масштаб 1:1. Скачать всё сразу: на главной странице репозитория **Code → Download ZIP**.
Өлшемдер миллиметрмен, масштаб 1:1. Барлығын жүктеу: репозиторийдің басты бетінде **Code → Download ZIP**.

## 3D-печать (STL)

![STL](preview_stl.png)

### Крылья — [wings](wings)
Хорда 100, размах 148, ось Ø4 на 25 % хорды.

| Файл | Что это |
|---|---|
| [NACA0012_c100_8taps.stl](wings/NACA0012_c100_8taps.stl) | NACA 0012, 8 точек отбора давления |
| [NACA0018_c100_12taps.stl](wings/NACA0018_c100_12taps.stl) | NACA 0018, 12 точек |
| [NACA4412_c100_8taps.stl](wings/NACA4412_c100_8taps.stl) | NACA 4412, 8 точек |
| [ClarkY_c100_8taps.stl](wings/ClarkY_c100_8taps.stl) | Clark Y, 8 точек |
| [S1223_c100_8taps.stl](wings/S1223_c100_8taps.stl) | S1223, 8 точек |
| [slat_flap](wings/slat_flap) | NACA 0018 с предкрылком и закрылком: основная часть (12 точек), предкрылок, закрылок, [сечение](wings/slat_flap/section.png). Щёки и диск — в разделе DXF |

### Тела — [bodies](bodies)

| Файл | Что это |
|---|---|
| [cylinder_D25_8taps.stl](bodies/cylinder_D25_8taps.stl) | Цилиндр Ø25, 8 точек |
| [prism_S30_8taps.stl](bodies/prism_S30_8taps.stl) | Треугольная призма, сторона 30, 8 точек |
| [sphere_D40_A.stl](bodies/sphere_D40_A.stl), [sphere_D40_B.stl](bodies/sphere_D40_B.stl) | Шар Ø40, две половины (винты и гайки M4) |
| [teardrop_D40_L120_top.stl](bodies/teardrop_D40_L120_top.stl), [teardrop_D40_L120_bottom.stl](bodies/teardrop_D40_L120_bottom.stl) | Каплевидное тело Ø40 × 120, две половины |

### Конфузоры — [confusors](confusors)

| Файл | Что это |
|---|---|
| [confusor_pipe_110.stl](confusors/confusor_pipe_110.stl) | Для трубы 110: Ø165 → Ø108 |
| [confusor_pipe_70.stl](confusors/confusor_pipe_70.stl) | Для трубы 70: Ø110 → Ø68 |
| [confusor_pipe_D47.stl](confusors/confusor_pipe_D47.stl) | Для трубы Ø47 внутри / Ø51 снаружи, с отборами давления |
| [confusor_diffuser_50x50.stl](confusors/confusor_diffuser_50x50.stl) | Вход диффузора: 100×100 → 50×50, гнездо по контуру пластин ([сечения](confusors/confusor_diffuser_50x50_sections.png)) |
| [confusor_conical_old.stl](confusors/confusor_conical_old.stl) | Прежний конфузор с прямыми стенками |
| [confusor_conical_inlet_ring.stl](confusors/confusor_conical_inlet_ring.stl) | Входное кольцо к прежнему конфузору |
| [grid_D110x25.stl](confusors/grid_D110x25.stl) | Решётка-спрямитель Ø110 × 25 |

### Переходы — [transitions](transitions)

| Файл | Что это |
|---|---|
| [pipe_110_to_70.stl](transitions/pipe_110_to_70.stl) | Переход 110 – 70 |
| [pipe_114_110.stl](transitions/pipe_114_110.stl) | Переход 114 – 110 |
| [pipe_51_74.stl](transitions/pipe_51_74.stl) | Переход 51 – 74 |
| [pipe_70_74.stl](transitions/pipe_70_74.stl) | Переход 70 – 74 |
| [diffuser_110x50_to_D110.stl](transitions/diffuser_110x50_to_D110.stl) | Выход диффузора: канал 110×50 → круг |
| [grid_to_pipe_110.stl](transitions/grid_to_pipe_110.stl) | Решётка Ø110 → труба 110 |
| [venturi_D47_D28.stl](transitions/venturi_D47_D28.stl) | Трубка Вентури Ø47 → Ø28, 8 точек |

## Файлы для резки (DXF) — [dxf_cutting](dxf_cutting)

![DXF](preview_dxf.png)

| Папка | Что внутри |
|---|---|
| [channel_8mm](dxf_cutting/channel_8mm) | Канал аэродинамической трубы, материал 8 мм: 4 панели, первая с окном |
| [diffuser](dxf_cutting/diffuser) | Диффузор, материал 5 мм: `plate_1`, `plate_2`, `side_1`, `side_2_taps` (8 отверстий под отборы). `plate_loose_slots` — поздний вариант пластины с более длинными пазами. `assembly.stl` — сборка для просмотра |
| [supports](dxf_cutting/supports) | Опоры канала, диффузора и труб (`pipe_support_1/2/3` — под трубы 110, 70 и 50) |
| [platforms_D120](dxf_cutting/platforms_D120) | Поворотные платформы Ø120 под крылья и тела; щёки крыла с предкрылком и закрылком (акрил 5 мм) |
| [covers_plugs](dxf_cutting/covers_plugs) | Крышки окна, крышка щелей и вставка под ПВД, заглушки (4 шт., 8 мм) |

**Перед резкой / Кесу алдында:**
- На платформах контур профиля или тела, осевые линии и надписи — справочные, их не резать. / Платформалардағы профиль контуры, ось сызықтары мен жазулар — анықтамалық, оларды кеспеңіз.
- Платформы под NACA 0018 с 12 точками пока нет. / 12 нүктелі NACA 0018 үшін платформа әзірше жоқ.
- Крыло с предкрылком и закрылком и вход диффузора с гнездом по контуру ещё не проверены в печати: сначала сделайте пробную деталь. / Алдыңғы қанатшасы мен қалқаншасы бар қанат және диффузор кірісі әлі басып тексерілмеген: алдымен сынақ бөлшегін жасаңыз.
