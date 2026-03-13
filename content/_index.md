---
title: ''
date: 2026-01-10
type: landing

design:
  # Default section spacing
  spacing: "6rem"

sections:
  - block: hero
    content:
      title: Оптимизация производительности приложений на JVM
      text: Тренинги для тех, кто в ответе за свой код на проде
      primary_action:
        text: Записаться
        url: https://aragozin.timepad.ru/events/
        icon: rocket-launch
      secondary_action:
        text: Посмотреть описание
        url: '#plan'
      # announcement:
        # text: "Открыта запись на занятия в марте"
        # link:
          # text: "Подробнее"
          # url: "https://java-rock-stars.timepad.ru/event/3654125/"
    design:
    #   spacing:
    #     padding: [0, 0, 0, 0]
    #     margin: [0, 0, 0, 0]
      # For full-screen, add `min-h-screen` below
      css_class: "dark"
      background:
        #color: "navy"
        image:
          # Add your image background to `assets/media/`.
          filename: duke/sport.jpg
          #filters:
          #  brightness: 0.1
          size: cover
          position: center
          parallax: true

  - block: markdown
    id: intro
    content:
      title: "Владеете инструментами – экономите время"
      # subtitle: "Мы проводим обучающие занятия для разработчиков на Java/Kotlin"
      text: |
        В Java десятки инструментов для анализа и оптимизации производительности. Но есть проблема – у них высокий порог входа. А когда прод лежит, читать документацию некогда.

        Мы научим вас работать с инструментами **до** того, как “пригорело”. Вы получите знания и навыки, которые сэкономят вам часы разбирательств и сократят простои критичных для бизнеса сервисов.
    design:
      columns: "1"
      # background:
        # color: "white"
      # spacing:
        # padding: [0, 0, 0, 0] 

  # - block: stats
  #   content:
  #     items:
  #       - statistic: "≈90М ₽"
  #         description: |
  #           Потеряли ИТ-компании в РФ
  #           за 2024 г. на&nbsp;программных сбоях и ошибках
  #       - statistic: "40%"
  #         description: |
  #           Простоев онлайн-сервисов
  #           случаются из-за проблем производительности
  #       - statistic: "10 часов"
  #         description: |
  #           Среднее время исправления performance-проблемы в&nbsp;JVM
  #   design:
  #     # Section background color (CSS class)
  #     css_class: "bg-gray-100 dark:bg-gray-900"
  #     # Reduce spacing
  #     spacing:
  #       padding: ["1rem", 0, "1rem", 0]

  # - block: markdown
  #   content:
  #     title: "Эти риски можно снизить📉"
  #     subtitle: "Даем разработчикам необходимые знания и навыки"
  #     text: |
  #       Если **заранее** получить необходимые знания и навыки,
  #       чтобы при появлении проблемы **сразу** приступать к анализу и исправлению,
  #       а не перебирать варианты во&nbsp;время пожара.
  #   design:
  #     columns: "1"
  #     background:
  #       color: "white"

  - block: markdown
    id: duke-waving
    content:
      # title: "Эти риски можно снизить📉"
      # subtitle: "Даем разработчикам необходимые знания и навыки"
      text: |
        ![Привет!](duke/waving-360.png)
    design:
      columns: "1"
      # background:
        # color: "white"
      spacing:
        padding: [0, 0, 0, 0]

  - block: team-showcase
    id: tutors
    content:
      title: Ведущие
      subtitle: Разработчики с большим боевым опытом
      text: Мы строим успешные высоконагруженные системы и готовы помочь в этом вам.
      user_groups:
        - Tutors
      sort_by: 'Params.last_name'
      sort_ascending: false
      # cta:
      #   text: Join Our Team
      #   url: /opportunities
      #   icon: user-plus
    design:
      show_role: true
      show_organizations: true
      show_interests: true
      show_social: true
      align: "center"
      # Section background color (CSS class)
      css_class: "bg-gray-50 dark:bg-gray-900"

  - block: features
    id: features
    content:
      title: Что дают тренинги?
      text: Все необходимые знания и полный набор навыков
      items:
        - name: Определение первопричин
          icon: magnifying-glass
          description: Научитесь точно находить первопричину проблемы, даже если у нее множество симптомов.
        - name: Повышение отзывчивости
          icon: bolt
          description: Освоите приемы ускорения приложений без&nbsp;существенных доработок в прикладном коде.
        - name: Превентивная диагностика
          icon: sparkles
          description: Узнаете, по каким признакам можно выявить потенциальные проблемы до их проявления.
        - name: Лучшие практики
          icon: code-bracket
          description: Получите множество советов по оптимизации производительности приложений на JVM.
        - name: Признание коллег
          icon: star
          description: Станете настоящим экспертом в области производительности своего проекта. 
        - name: Грамотная архитектура
          icon: rectangle-group
          description: Сможете без труда проектировать и&nbsp;развивать высоконагруженные системы.

  - block: markdown
    id: pricing
    content:
      title: "Стоимость"
      text: |
        Зависит от продолжительности учебного модуля:
        
        * Три дня &dash; 30 000 ₽
        * Два дня &dash; 20 000 ₽
        * Один день &dash; 10 000 ₽.
        
        При покупке нескольких модулей на каждый следующий дается **скидка 20%**. 

        Финальная стоимость каждого модуля с&nbsp;учетом скидок доступна на&nbsp;его странице [регистрации](https://aragozin.timepad.ru/events/).
    design:
      columns: "1"

  - block: cta-image-paragraph
    id: plan
    content:
      items:
        - title: Базовые техники профилирования
          text: |
            Ведущий: **Алексей Рагозин**<br/>
            <br/>
            **<ins>[Скачать](uploads/profiling.pdf)</ins>** описание модуля.<br/>
            Основные разделы:
          feature_icon: check
          features:
            - "Методы профилирования"
            - "Профайлеры и их особенности"
            - "Кейсы и советы по применению"
          image: screenshots/flamegraph.png
          button:
            text: Записаться
            url: https://aragozin.timepad.ru/event/3780615/

        - title: "Память JVM: анализ дампов кучи и утечек памяти"
          text: |
            Ведущий: **Владимир Плизга**<br/>
            <br/>
            **<ins>[Скачать](uploads/heap-dumps.pdf)</ins>** описание модуля.<br/>
            Основные разделы:
          feature_icon: bolt
          features:
            - "Основы устройства кучи и работы GC"
            - "Методы получения и анализа дампов памяти"
            - "Способы обнаружения и устранения утечек"
          image: screenshots/mat.png
          button:
            text: Записаться
            url: https://aragozin.timepad.ru/event/3780696/

        - title: Мониторинг JVM
          text: |
            Ведущий: **Владимир Плизга**<br/>
            <br/>
            **<ins>[Скачать](uploads/metrics.pdf)</ins>** описание модуля.<br/>
            Основные разделы:
          feature_icon: check
          features:
            - "Источники полезных метрик: от JMX до ОС"
            - "Инструменты мониторинга: от консоли до Grafana"
            - "Лучшие практики по работе с метриками"
          image: screenshots/grafana-jvm-narrow.png
          button:
            text: Записаться
            url: https://aragozin.timepad.ru/event/3780697/

        - title: "Java Flight Recorder и Mission&nbsp;Control: глубокое погружение"
          text: |
            Ведущий: **Алексей Рагозин**<br/>
            <br/>
            **<ins>[Скачать](uploads/jfr.pdf)</ins>** описание модуля.<br/>
            Основные разделы:
          feature_icon: bolt
          features:
            - "Возможности и ограчения JFR"
            - "Анализ JFR записей в Mission Control"
            - "Новейшие и кастомные события"
          image: screenshots/jmc.jpg
          button:
            text: Записаться
            url: https://aragozin.timepad.ru/event/3780698/

        - title: "JVM, Linux, контейнеры"
          text: |
            Ведущий: **Алексей Рагозин**<br/>
            <br/>
            **<ins>[Скачать](uploads/containers.pdf)</ins>** описание модуля.<br/>
            Основные разделы:
          feature_icon: check
          features:
            - "Потоки, JIT и ресурсы CPU в Linux"
            - "Структура памяти в JVM и Linux"
            - "Лимиты на ресурсы контейнеров с JVM"
          image: duke/duke-n-pin.png
          button:
            text: Записаться
            url: https://aragozin.timepad.ru/event/3780700/

        - title: "Многопоточность JVM: проблемы и их диагностика"
          text: |
            Ведущий: **Алексей Рагозин**<br/>
            <br/>
            **<ins>[Скачать](uploads/multithreading.pdf)</ins>** описание модуля.<br/>
            Основные разделы:
          feature_icon: bolt
          features:
            - "Дампы потоков и ресурсные метрики"
            - "Дедлоки и гонки на ресурсах"
            - "Утечки в многопоточных моделях"
          image: screenshots/visual-vm-threads.jpg
          button:
            text: Записаться
            url: https://aragozin.timepad.ru/event/3780701/


    design:
      # Section background color (CSS class)
      css_class: "bg-gray-100 dark:bg-gray-900"

  - block: markdown
    id: duke-thumbup
    content:
      # title: "Эти риски можно снизить📉"
      # subtitle: "Даем разработчикам необходимые знания и навыки"
      text: |
        ![Привет!](duke/thumbup-360.png)
    design:
      columns: "1"
      # background:
        # color: "white"
      spacing:
        padding: [0, 0, 0, 0] 

  - block: testimonials
    id: feedback
    content:
      title: "Отзывы участников"
      text: "Посмотрите, что пишут участники прошлых тренингов"
      items:
        - name: "Анна С."
          role: "Backend-разработчик, Java/Kotlin (октябрь 2025)"
          # Upload image to `assets/media/` and reference the filename here
          # image: "testimonial-1.jpg"
          text: | 
            Побывала на всех трёх занятиях в прошлом году. 
            Курс оказался очень полезным, особенно с точки зрения практики: 
            что, где смотреть? что вообще может дать тот или иной инструмент
        - name: "Рустам К."
          role: "Java-разработчик (сентябрь 2024)"
          # Upload image to `assets/media/` and reference the filename here
          # image: "testimonial-1.jpg"
          text: | 
            Проходил осенью тренинг по потокам и памяти. Очень доступная подача материала, порадовало большое количество живых примеров в рантайме. Для меня это был первый структурированный опыт погружения в тему, позже помогло при решении боевой задачи. Рекомендую!
        - name: "Георгий Е."
          role: "Инженер-программист, Java (июль 2024)"
          # Upload image to `assets/media/` and reference the filename here
          # image: "testimonial-1.jpg"
          text: | 
            Было очень интересно и концентрированно, каждую тему Владимир подробно раскрывает, в итоге появляется какое-то понимание происходящего.
            В целом - советую) Великолепный способ вкатиться в, как мне кажется, сеньорные области java-разработки.            
    design:
      # spacing:
        # Reduce bottom spacing so the testimonial appears vertically centered between sections
        # padding: ["6rem", 0, 0, 0]
      columns: "2"

  - block: cta-card
    content:
      title: Будь готов к любым инцидентам! 🥷
      text: Освой инструменты сегодня, чтобы завтра уверенно применять их, не&nbsp;тратя время на изучение.
      button:
        text: Записаться
        url: https://aragozin.timepad.ru/events/
    design:
      card:
        # Card background color (CSS class)
        css_class: "bg-primary-300"
        css_style: ""

  - block: markdown
    id: archive
    content:
      title: "Материалы прошедших занятий"
      text: |
        Посмотреть видеозаписи, слайды, демо-проекты и другие материалы наших прошлых занятий можно на [странице Архив](archive/).
    design:
      columns: "1"

  - block: markdown
    id: duke-stand
    content:
      text: |
        ![Привет!](duke/stand-360.png)
    design:
      columns: "1"
      # background:
        # color: "white"
      spacing:
        padding: [0, 0, 0, 0]        
---
