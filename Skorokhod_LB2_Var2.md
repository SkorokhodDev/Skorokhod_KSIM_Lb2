# Звіт з лабораторної роботи №2
**Тема:** Редагування імітаційних моделей у середовищі NetLogo.
**Варіант:** 2. Climate Change.

## 1. Опис внесених змін до логіки моделі

### Зміни згідно з варіантом:
1. **Можливість вказівки початкової кількості хмар.**
   Додано глобальний параметр initial-clouds. У процедурі `setup` після ініціалізації світу викликається цикл repeat `initial-clouds [ add-cloud ]`, який автоматично генерує задану кількість хмар на старті симуляції.
2. **Зміна кута падіння нових сонячних променів протягом часу.**
   У процедурі create-sunshine фіксований кут `160` замінено на динамічну формулу 180 + (45 * sin (ticks * 2)), що плавно змінює напрямок падіння променів від 135 до 225 градусів залежно від модельного часу. Також початкову координату появи променів змінено на `random-xcor`, щоб промені рівномірно досягали поверхні Землі під будь-яким кутом.

### Власна зміна:
3. **Затримка інфрачервоного випромінювання хмарами.**
   У процедурі run-IR додано перевірку зіткнення теплових променів із хмарами. З ймовірністю 50% хмара відбиває інфрачервоний промінь назад до поверхні Землі. Це робить модель реалістичнішою, оскільки в природі хмари не лише відбивають сонячне світло, а й частково утримують тепло в атмосфері.

Код програми:
```NetLogo
globals [
  sky-top        ;; y coordinate of top row of sky
  earth-top      ;; y coordinate of top row of earth
  temperature    ;; overall temperature
  initial-clouds ;; початкова кількість хмар (можна змінювати в setup)
]

breed [rays ray]     ;; packets of sunlight
breed [IRs IR]       ;; packets of infrared radiation
breed [heats heat]   ;; packets of heat energy
breed [CO2s CO2]     ;; packets of carbon dioxide

breed [clouds cloud]
clouds-own [cloud-speed cloud-id]

;;
;; Setup Procedures
;;

to setup
  clear-all
  set-default-shape rays "ray"
  set-default-shape IRs "ray"
  set-default-shape clouds "cloud"
  set-default-shape heats "dot"
  set-default-shape CO2s "CO2-molecule"
  setup-world
  set temperature 12
  ;; Зміна за варіантом: початкова кількість хмар
  set initial-clouds 8
  repeat initial-clouds [ add-cloud ]
  reset-ticks
end

to setup-world
  set sky-top max-pycor - 5
  set earth-top 0
  ask patches [
    if pycor > sky-top [
      set pcolor scale-color white pycor 22 15
    ]
    if pycor <= sky-top and pycor > earth-top [
      set pcolor scale-color blue pycor -20 20
    ]
    if pycor < earth-top
      [ set pcolor red + 3 ]
    if pycor = earth-top
      [ update-albedo ]
  ]
end

;;
;; Runtime Procedures
;;

to go
  ask clouds [ fd cloud-speed ]
  run-sunshine
  ask patches with [pycor = earth-top]
    [ update-albedo ]
  run-heat
  run-IR
  run-CO2
  tick
end

to update-albedo
  set pcolor scale-color green albedo 0 1
end

to add-cloud
  let sky-height sky-top - earth-top
  let y earth-top + (random-float (sky-height - 4)) + 2
  let speed (random-float 0.1) + 0.01
  let x random-xcor
  let id 0
  if any? clouds
  [ set id max [cloud-id] of clouds + 1 ]

  create-clouds 3 + random 20
  [
    set cloud-speed speed
    set cloud-id id
    setxy x + random 9 - 4
          y + 2.5 + random-float 2 - random-float 2
    set color white
    set size 2 + random 2
    set heading 90
  ]
end

to remove-cloud
  if any? clouds [
    let doomed-id one-of remove-duplicates [cloud-id] of clouds
    ask clouds with [cloud-id = doomed-id]
      [ die ]
  ]
end

to run-sunshine
  ask rays [
    if not can-move? 0.3 [ die ]
    fd 0.3
  ]
  create-sunshine
  reflect-rays-from-clouds
  encounter-earth
end

;; Зміна за варіантом: зміна кута падіння сонячних променів протягом доби
to create-sunshine
  if 10 * sun-brightness > random 50 [
    create-rays 1 [
      set heading 180 + (45 * sin (ticks * 2))
      set color yellow
      setxy random-xcor max-pycor
    ]
  ]
end

to reflect-rays-from-clouds
  ask rays with [any? clouds-here] [
    set heading 180 - heading
  ]
end

to encounter-earth
  ask rays with [ycor <= earth-top] [
    ifelse 100 * albedo > random 100
      [ set heading 180 - heading ]
      [ rt random 45 - random 45
        set color red - 2 + random 4
        set breed heats ]
  ]
end

to run-heat
  set temperature 0.99 * temperature + 0.01 * (12 + 0.1 * count heats)
  ask heats
  [
    let dist 0.5 * random-float 1
    ifelse can-move? dist
      [ fd dist ]
      [ set heading 180 - heading ]
    if ycor >= earth-top [
      ifelse temperature > 20 + random 40
              and xcor > 0 and xcor < max-pxcor - 8
        [ set breed IRs
          set heading 20
          set color magenta ]
        [ set heading 100 + random 160 ]
    ]
  ]
end

to run-IR
  ask IRs [
    if not can-move? 0.3 [ die ]
    fd 0.3
    if ycor <= earth-top [
      set breed heats
      rt random 45
      lt random 45
      set color red - 2 + random 4
    ]
    if any? CO2s-here
      [ set heading 180 - heading ]
    ;; Власна зміна: хмари частково затримують інфрачервоне випромінювання (ймовірність 50%)
    if any? clouds-here and random 100 < 50
      [ set heading 180 - heading ]
  ]
end

to add-CO2
  let sky-height sky-top - earth-top
  create-CO2s 25 [
    set color green
    setxy random-xcor
          earth-top + random-float sky-height
  ]
end

to remove-CO2
  repeat 25 [
    if any? CO2s [
      ask one-of CO2s [ die ]
    ]
  ]
end

to run-CO2
  ask CO2s [
    rt random 51 - 25
    let dist 0.05 + random-float 0.1
    if [not shade-of? blue pcolor] of patch-ahead dist
      [ set heading 180 - heading ]
    fd dist
  ]
end
```

---

## 2. Обчислювальний експеримент

**Мета:** Дослідити вплив початкової кількості хмар initial-clouds на глобальну температуру планети в модифікованій моделі.

**Початкові умови:**
- `sun-brightness` = 1.0
- `albedo` = 0.6
- `CO2 amount` = 0
- Тривалість одного тесту: 1000 тіків.

| Початкова кількість хмар | Температура на 1000-му тіку |
|--------------------------|-----------------------------|
| 0                        | 19,1                        |
| 2                        | 17,7                        |
| 4                        | 16,5                        |
| 6                        | 16,1                        |
| 8                        | 15,6                        |

Графік:
![Графік:](lb2_var2.png)

**Висновок:** 
Зі збільшенням початкової кількості хмар від 0 до 8 температура на 1000-му тіку стабільно та послідовно знижується з 19,1 до 15,6 градусів. Попри додану здатність хмар частково затримувати інфрачервоне випромінювання, їхній основний охолоджувальний ефект - відбиття вхідних сонячних променів назад у космос залишається домінуючим. Чим більша хмарність на старті симуляції, тим менше сонячної енергії досягає земної поверхні, що призводить до помітного зниження глобальної температури планети.