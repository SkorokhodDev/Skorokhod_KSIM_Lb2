# Звіт з лабораторної роботи №2
**Тема:** Редагування імітаційних моделей у середовищі NetLogo.
**Варіант:** 3 (Virus).

## 1. Опис внесених змін до логіки моделі

### Зміни згідно з варіантом:
1. **Вплив віку на інфікування та результат захворювання.**
   У процедурі `infect` базовий параметр `infectiousness` тепер масштабується залежно від віку агента (age / lifespan): молоді агенти мають знижений ризик зараження (коефіцієнт від 0.7), а літні — підвищений (до 1.7). У процедурі recover-or-die шанс на одужання chance-recover пропорційно зменшується з віком (від коефіцієнта 1.2 для молодих до 0.4 для літніх), що імітує слабший імунітет у старшого покоління.
2. **Вплив поширення захворювання на народжуваність.**
   У процедурі `reproduce` ймовірність появи нового агента зменшується пропорційно поточному відсотку інфікованих (chance-reproduce * (1 - (%infected / 100))). Під час масштабної епідемії приріст населення сповільнюється.
3. **Регулювання тривалості імунітету та повторного зараження.**
   Додано параметри immunity-duration (тривалість імунітету в тижнях) та reinfection-chance (ймовірність захворіти повторно, маючи імунітет). У процедурі infect агенти зі статусом immune тепер можуть знову перейти у стан sick з ймовірністю reinfection-chance.

### Власна зміна:
4. **Зниження рухливості хворих агентів (імітація постільного режиму / слабкості).**
   У процедурі `move` швидкість пересування інфікованих агентів зменшено з `1` до `0.3` клітинки за такт. Це робить модель реалістичнішою, оскільки хворі люди зазвичай менш активні та рідше переміщуються, що частково стримує миттєве поширення вірусу.

Код зміненої програми:

```NetLogo
turtles-own
  [ sick?                ;; if true, the turtle is infectious
    remaining-immunity   ;; how many weeks of immunity the turtle has left
    sick-time            ;; how long, in weeks, the turtle has been infectious
    age ]                ;; how many weeks old the turtle is

globals
  [ %infected            ;; what % of the population is infectious
    %immune              ;; what % of the population is immune
    lifespan             ;; the lifespan of a turtle
    chance-reproduce     ;; the probability of a turtle generating an offspring each tick
    carrying-capacity    ;; the number of turtles that can be in the world at one time
    immunity-duration    ;; how many weeks immunity lasts
    reinfection-chance ] ;; ймовірність повторного зараження (%)

;; The setup is divided into four procedures
to setup
  clear-all
  setup-constants
  setup-turtles
  update-global-variables
  update-display
  reset-ticks
end

;; We create a variable number of turtles of which 10 are infectious,
;; and distribute them randomly
to setup-turtles
  create-turtles number-people
    [ setxy random-xcor random-ycor
      set age random lifespan
      set sick-time 0
      set remaining-immunity 0
      set size 1.5  ;; easier to see
      get-healthy ]
  ask n-of 10 turtles
    [ get-sick ]
end

to get-sick ;; turtle procedure
  set sick? true
  set remaining-immunity 0
end

to get-healthy ;; turtle procedure
  set sick? false
  set remaining-immunity 0
  set sick-time 0
end

to become-immune ;; turtle procedure
  set sick? false
  set sick-time 0
  set remaining-immunity immunity-duration
end

;; This sets up basic constants of the model.
to setup-constants
  set lifespan 50 * 52      ;; 50 times 52 weeks = 50 years = 2600 weeks old
  set carrying-capacity 300
  set chance-reproduce 1
  set immunity-duration 52  ;; тривалість імунітету в тижнях
  set reinfection-chance 10 ;; вірогідність повторного зараження у % 
end

to go
  ask turtles [
    get-older
    move
    if sick? [ recover-or-die ]
    ifelse sick? [ infect ] [ reproduce ]
  ]
  update-global-variables
  update-display
  tick
end

to update-global-variables
  if count turtles > 0
    [ set %infected (count turtles with [ sick? ] / count turtles) * 100
      set %immune (count turtles with [ immune? ] / count turtles) * 100 ]
end

to update-display
  ask turtles
    [ if shape != turtle-shape [ set shape turtle-shape ]
      set color ifelse-value sick? [ red ] [ ifelse-value immune? [ grey ] [ green ] ] ]
end

;; Turtle counting variables are advanced.
to get-older ;; turtle procedure
  set age age + 1
  if age > lifespan [ die ]
  if immune? [ set remaining-immunity remaining-immunity - 1 ]
  if sick? [ set sick-time sick-time + 1 ]
end

;; Моя ідея: Хворі агенти пересуваються повільніше (імітація слабкості / самоізоляції)
to move ;; turtle procedure
  rt random 100
  lt random 100
  ifelse sick?
    [ fd 0.3 ]
    [ fd 1 ]
end

;; Зміни за варіантом: вплив віку на зараження + можливість повторного зараження
to infect ;; turtle procedure
  ask other turtles-here with [ not sick? ]
    [ ifelse not immune?
        [ let effective-infectiousness infectiousness * (0.7 + (age / lifespan))
          if random-float 100 < effective-infectiousness
            [ get-sick ] ]
        [ if random-float 100 < reinfection-chance
            [ get-sick ] ] ]
end

;; Зміна за варіантом: вплив віку на шанс одужання
to recover-or-die ;; turtle procedure
  if sick-time > duration
    [ let effective-recover chance-recover * (1.2 - 0.8 * (age / lifespan))
      ifelse random-float 100 < effective-recover
        [ become-immune ]
        [ die ] ]
end

;; Зміна за варіантом: вплив відсотка інфікованих на народжуваність
to reproduce
  let effective-reproduce chance-reproduce * (1 - (%infected / 100))
  if count turtles < carrying-capacity and random-float 100 < effective-reproduce
    [ hatch 1
      [ set age 1
        lt 45 fd 1
        get-healthy ] ]
end

to-report immune?
  report remaining-immunity > 0
end

to startup
  setup-constants ;; so that carrying-capacity can be used as upper bound of number-people slider
end
```

---

## 2. Обчислювальний експеримент

**Мета:** Дослідити, як доданий параметр вірогідності повторного зараження (reinfection-chance) впливає на максимальний відсоток хворих та фінальний розмір популяції у модифікованій моделі.

**Початкові умови:**
- `number-people` = 150
- `infectiousness` = 65%
- `chance-recover` = 55%
- `duration` = 25 weeks
- `immunity-duration` = 52 weeks
- Тривалість одного тесту: 5 років

| Вірогідність повторного зараження (`reinfection-chance`), % | Максимальний `%infected` | Фінальний розмір популяції (`total`) |
| ----------------------------------------------------------- | ------------------------ | ------------------------------------ |
| 15                                                          | 38,4                     | 267                                  |
| 30                                                          | 41,4                     | 262                                  |
| 45                                                          | 39,7                     | 261                                  |
| 60                                                          | 48,1                     | 258                                  |
| 75                                                          | 56.3                     | 256                                  |

Графік:
![Графік:](lb2_var3.png)

**Висновок:** 
Зі збільшенням вірогідності повторного зараження (reinfection-chance) від 15% до 75% простежується чітка тенденція до зростання пікового навантаження на популяцію: максимальний відсоток інфікованих зріс з 38.4% до 56.3% (з незначним стохастичним коливанням при значенні 45%). Одночасно з цим фінальний розмір популяції послідовно зменшується з 267 до 256 осіб. Це пояснюється комплексною дією внесених змін: повторні інфікування послаблюють ефект колективного імунітету, частіше піддаючи ризику смертності старших агентів, а вищий відсоток хворих додатково гальмує народжуваність нових агентів. Водночас популяція не вимирає завдяки зниженій рухливості хворих, що стримує миттєве поширення вірусу.