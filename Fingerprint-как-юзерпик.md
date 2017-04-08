Просто идея. Забавно, но картинка из fingerprint'а, свернутая в 4 строки, выглядит вполне
себе как уникальный юзерпик:

    F62E5BCDA4
    FAE4F82370
    DA0C6F2069
    7B8F8447EF

Причем фон каждой группы из шести символов можно раскрасить в уникальный цвет -- ведь это же
тот же самый HTMLный RGB. Исключением будут последние 4х символа (к цвету фона которых можно
добавлять последнюю пару байтов, FF например).  А для того, чтобы текст всегда читался,
для темных фонов можно задать белый шрифт вместо черного:

```html
<code style="color: black">
  <span style="background-color: #F62E5B">F62E5B</span><span style="background-color: #CDA4FA">CDA4<br>
  FA</span><span style="background-color: #E4F823">E4F823</span><span style="background-color: #70DA0C">70<br>
  DA0C</span><span style="color: #FFFFFF; background-color: #6F2069">6F2069</span><br>
  <span style="color: #FFFFFF; background-color: #7B8F84">7B8F84</span><span style="background-color: 
  #47EFFF">47EF</span>
</code>
```
Чем не способ визуальной идентификации?  У разных людей взгляд будет выхватывать разные части
"юзерпика", тем самым верифицируя подпись еще и глазами/памятью. Т.е. если кто-то вылезет
выступать от чужого имени, народ это сразу заметит ("у него не сиреневое DF6A07! это не Навальный!!!").

Можно цветовую гамму и в одну строку задать, тоже помогает различать части идентификатора:

```html
<code style="color: black">
  <span style="background-color: #F62E5B">F62E5B</span>
  <span style="background-color: #CDA4FA">CDA4FA</span>
  <span style="background-color: #E4F823">E4F823</span>
  <span style="background-color: #70DA0C">70DA0C</span>
  <span style="color: #FFFFFF; background-color: #6F2069">6F2069</span>
  <span style="color: #FFFFFF; background-color: #7B8F84">7B8F84</span>
  <span style="background-color: #47EFFF">47EF</span>
</code>
```

[Пример того, как это будет выглядеть](https://jsfiddle.net/pwgcoLdd/)