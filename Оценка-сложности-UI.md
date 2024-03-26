# Таблица с последовательностями действий для осуществления сценариев использования для разрабатываемого интерфейса

| |Просмотр чая | Добавление чая | Добавление чая в избранное  | Использование фильтрации | Просмотр чаепития | Добавление чаепития | 
-- | -- | -- | -- | -- | -- | -- |
Клик | 1 | 2 | 2 | 2 | 1 | 2 |
Двойной клик | 0 | 0 | 0 | 0 | 0 | 0 |
Множественное касание | 0 | 0 | 0 | 0 | 0 | 0 |
Микрофон | 0 | 0 | 0 | 0 | 0 | 0 |
Ожидание | 0 | 0 | 0 | 0 | 0 | 0 |
Физические кнопки | 0 | 0 | 0 | 2 | 0 | 3 |
Прокрутка | 1 | 0 | 0 | 1 | 1 | 1 |
Ввод текста | 0 | 2 | 0 | 2 | 2 | 1 |
Фотография  | 0 |1 | 0 | 0 | 0 | 0 |
Итого | 2 | 5 | 2 | 7 | 2 | 7 |

## Сценарии использования


### Просмотр чая
Требуется один клик


![uc1-1](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/906fe92c-d9d5-4a8c-a729-9e574ed444e3)



### Добавление чая
Требуется два клика, два ввода текста и прокрутка


![uc2-1](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/0a4765a1-c424-475e-bb8f-a92a34ca3248)
![uc2-2](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/531839b3-76a1-4099-836b-35c6fd7fce8c)


### Добавление чая в избранное
Требуется два клика


![uc1-1](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/9d13d4d2-f9e6-40cc-933a-511cc471cb91)
![uc-3-2](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/5bbb37f6-a5f1-42a2-b6bf-5fd4282a7c77)


### Фильтраци
Требуется два клика, два ввода текста, прокрутка и нажаите двух физических кнопок


![uc4-1](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/4e61e4da-9771-4593-a960-c860536722a6)
![uc4-2](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/750c4c6a-f028-4791-b058-0cc84a4c754e)


### Просмотр чаепитий

Требуется два клика


![uc5-1](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/861cc087-f9c9-4839-80ea-c156bf6a402d)
![uc5-2](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/5ecc0a11-2914-4697-bcaa-cf2c99a438e2)


### Добавление чаепития

Требуется два клика, ввода текста, прокрутка и нажатие трех физических кнопок


![uc5-1](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/094436de-7d17-405e-9b76-48a8233ebbd6)
![uc-6-2](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/eceb3d7d-d5d7-4fe2-81fd-00e6b91337c0)
![uc-6-3](https://github.com/moevm/adfmp1h24-tea-catalog/assets/71750688/afdf1c96-5078-4b48-9e81-8bc9654ef9e8)


### Способы упрощения последовательности
Для каждого из рассмотренных сценариев использование число кликов не велико, кроме "Добавления чаепития" и "Использование фильтрации", поскольку формы являются перегруженными количеством полей необходимых для заполнения. Решением проблемы со сценарием "Использование фильтрации" является возможность предлагать пользователю выбирать фильтры по истории запросов. Для решения проблемы со сценарием "Добавления чаепития" является автозаполнения даты и времени для чаепития, а также использование данных по посуде и типу воды с прошлых чаепитий.



# Таблица с последовательностями действий для осуществления сценариев использования для приложения MyTeaPal

|                       | Просмотр чая | Добавление чая | Добавление чая в избранное | Использование фильтрации | Просмотр чаепития | Добавление чаепития | 
|-----------------------|--------------|----------------|----------------------------|--------------------------|-------------------|---------------------|
| Клик                  | 3            | 6              | 4                          | 5                        | 3                 | 6                   |
| Двойной клик          | 0            | 0              | 0                          | 0                        | 0                 | 0                   |
| Множественное касание | 0            | 0              | 0                          | 0                        | 0                 | 0                   |
| Микрофон              | 0            | 0              | 0                          | 0                        | 0                 | 0                   |
| Ожидание              | 0            | 0              | 0                          | 0                        | 0                 | 0                   |
| Физические кнопки     | 0            | 1              | 0                          | 0                        | 0                 | 0                   |
| Прокрутка             | 1            | 2              | 1                          | 1                        | 1                 | 1                   |
| Ввод текста           | 0            | 1              | 0                          | 0                        | 0                 | 0                   |
| Фотография            | 0            | 1              | 0                          | 0                        | 0                 | 0                   |
| Итого                 | 4            | 11             | 5                          | 6                        | 4                 | 7                   |

## Сценарии использования
### Просмотр чая

Требуется 3 клика и прокрутка

<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/af83b861-2dd0-49c7-990a-1de19a7c174b" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/dc6a7f8a-653e-4e31-988d-48ea62b6b77a" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/06e8302f-18b3-4789-8256-c71c45cd2e4a" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/c6ef2377-250b-41d6-b018-e5d278e5b710" width=400 />
    </p>
<p align="center">
    <img src="" width=400 />
    </p>

### Добавление чая

Требуется 6 кликов, 2 прокрутки, ввод текста, выбор фото и физическая кнопка

<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/de0aeff9-be60-4f41-910a-7d340e97eddc" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/26432556-106b-4666-b5a4-087b53373c91" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/e0331691-2363-4504-acd6-e22a31359bc2" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/8611cf78-359a-49ef-91a8-30504f5c9e11" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/c8ab43bf-9d5e-4b9c-804b-89f2f70ef03d" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/c90793b6-88bd-4512-b26a-39b1e82a451b" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/960dcb1f-8e15-4c19-a294-94d44b47b997" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/1a1086d4-7dd0-4fd8-aac3-3910d5f0d36a" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/81c66fe5-47a8-4a78-994b-4b6f26973a42" width=400 />
    </p>


### Добавление чая в избранное

Требуется 4 клика и прокрутка

<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/af83b861-2dd0-49c7-990a-1de19a7c174b" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/dc6a7f8a-653e-4e31-988d-48ea62b6b77a" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/06e8302f-18b3-4789-8256-c71c45cd2e4a" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/f2615a63-ac94-4bfb-b3d6-1a1e2917e6b1" width=400 />
    </p>
<p align="center">
    <img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/71726365/735633a1-7f33-4cc8-bd32-18acf57d33c3" width=400 />
    </p>

### Использование фильтрации

Требуется 5 кликов и 1 прокрутка

<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/634c7437-cbfd-42bf-8925-7ba7ee3e7697" width=400 />
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/9b2852bf-63ad-4220-8b3f-fa2d65c5f052" width=400 />
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/f4120203-4462-4e94-ad69-1e2354cd2cfb" width=400 />
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/42211a65-e5c4-4d1c-addd-4bf6846628fd" width=400 />
</p>

### Просмотр чаепития

Требуется 3 клика и 1 прокрутка
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/b4d27c38-e820-4d35-969d-c6677ff0a0b4" width=400 />
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/438c9775-88b8-4ac0-a7bb-748cbb6efcdb" width=400 />
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/238a6d7c-0e24-4f9e-8754-a11af0c6f0b3" width=400/>
</p>

### Добавление чаепития

Требуется 6 кликов и 1 прокрутка

<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/09312d8d-19b2-4a50-89f2-8ba858d64abe" width=400/>
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/be8e6819-0fe9-4511-a3ae-5f0691b4144a" width=400/>
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/0ad45123-0580-4a02-9a3c-cec3796e2dfa" width=400/>
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/620b3e72-8c69-4793-96a4-1bd94ed6e0b5" width=400/>
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/c3801497-d222-49a9-9482-40102467cbf7" width=400/>
</p>
<p align="center">
<img src="https://github.com/moevm/adfmp1h24-tea-catalog/assets/41806088/e2665748-3a8a-4acf-9202-d35b301a15b6" width=400/>
</p>

## Вывод по итогам сравнения
Наше приложение требует меньше или столько же действий во всех случаях по сравнению с аналогом, но требует улучшений, которые описаны выше.



