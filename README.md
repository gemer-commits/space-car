<div align="center">

# 🚀 SPACE CAR

**Dodge Challenger SRT, дрейфующий в открытом космосе**
*A Dodge Challenger SRT drifting through deep space: a short Blender animation*

![Blender](https://img.shields.io/badge/Blender-3D-F5792A?style=for-the-badge&logo=blender&logoColor=white)
![Resolution](https://img.shields.io/badge/1920×1080-24_fps-111111?style=for-the-badge)
![Frames](https://img.shields.io/badge/392_кадра-16_сек-C8102E?style=for-the-badge)
![Render](https://img.shields.io/badge/рендер-~11.5_ч-4B0082?style=for-the-badge)

<img src="media/preview.gif" width="720" alt="Space Car preview">

### [▶ Смотреть ролик в 1080p](space_car_final_1080p.mp4)

</div>

---

## 🎬 Кадры

<p align="center">
  <img src="media/front.jpg" width="49%" alt="Front view">
  <img src="media/rear.jpg" width="49%" alt="Rear view">
</p>

## 📊 Проект в цифрах

<div align="center">

| ⏱ Всего | 🛠 Работа над сценой | 🖥 Рендер финала | 🎞 Кадров | 🧪 Тестовых анимаций |
|:---:|:---:|:---:|:---:|:---:|
| **~22 ч** | **~4 ч** | **~11,5 ч** | **392** | **4** |

</div>

- **~1,8 минуты** на один финальный кадр
- **~1 500** превью-кадров на тестовые пролёты, прежде чем камера легла как надо
- **2,8 ГБ** исходников: модели, текстуры, VDB-облака, рендеры

## 🗓 Как это было

```
08.12  23:19  ▸ старт: скачаны модель машины и пак объёмных облаков
       23:29  ▸ сборка сцены: свет, материалы, звёздное небо
09.12  00:01  ▸ тестовая анимация #1 (392 кадра превью)
       00:35  ▸ тестовая анимация #2
       01:11  ▸ тестовая анимация #3
       01:33  ▸ тестовая анимация #4, финальная траектория камеры
       03:25  ▸ сцена готова, запуск финального рендера
       05:37  ▸ ⏸ пауза
       11:39  ▸ ▶ рендер продолжен
       21:04  ▸ последний кадр готов
       21:14  ▸ ✅ сборка MP4 + версия с плёночным зерном
```

## 🛠 Пайплайн

```
Модель (glTF) → Blender: сцена · свет · камера → превью-пролёты ×4
             → финальный рендер PNG-секвенцией → FFmpeg → MP4 (чистый + grain)
```

## 📦 Ассеты и лицензии

> Исходный `.blend`, 3D-модели и облака в репозиторий **не входят**: лицензии авторов не разрешают их распространять.

| Ассет | Автор | Лицензия |
|---|---|---|
| [Dodge Challenger SRT Demon 170](https://sketchfab.com/3d-models/dodge-challenger-srt-demon-170-0e79dfd35a3745edab78c7909b0352f7) | [RPMRender](https://sketchfab.com/RPMRender) | Sketchfab Standard |
| Dodge Challenger SRT Hellcat | <!-- TODO: автор --> Sketchfab | — |
| Free VDB Volumetric Cloud Pack v1.15 | Studio Speets | Free |

<sub>Dodge, Challenger и SRT являются товарными знаками их владельцев. Это некоммерческий учебный проект.</sub>

---

<div align="center">

Сделал **Рақымжан Мұханбеткерей** · [@gemer-commits](https://github.com/gemer-commits)

</div>
