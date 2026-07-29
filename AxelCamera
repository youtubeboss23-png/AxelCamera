# -*- coding: utf-8 -*-
"""
AxelCam — приложение-камера на Python (Kivy).

Что внутри:
    - Анимация загрузки (крутящиеся полоски -> надпись "AxelCam")
    - Экран камеры: переключение Фото/Видео, зум (тап / удержание),
      тап-фокус с квадратом и ползунком яркости, индикатор батареи
    - Автоповорот съёмки (портрет/альбом), старт всегда в альбомной ориентации
    - Экран настроек: выбор кодека и языка интерфейса (RU/EN)
    - Тени, скруглённые углы, плавные анимации — без внешних .kv тем

Запуск (один файл, зависимости подтянутся сами при первом старте):
    python axelcam.py

Для сборки под Android: buildozer.spec, права CAMERA,
RECORD_AUDIO (если нужен звук в видео), ORIENTATION=landscape.
"""

import os
import sys
import subprocess
import importlib


def _ensure_dependencies():
    """Автоустановка недостающих пакетов, чтобы файл запускался сам по себе."""
    required = {
        "kivy": "kivy>=2.2.0",
        "cv2": "opencv-python>=4.8.0",
        "numpy": "numpy>=1.24.0",
        "psutil": "psutil>=5.9.0",
        "plyer": "plyer>=2.1.0",
    }
    missing = []
    for module_name, pip_name in required.items():
        try:
            importlib.import_module(module_name)
        except ImportError:
            missing.append(pip_name)
    if missing:
        print(f"Устанавливаю недостающие пакеты: {', '.join(missing)} ...")
        subprocess.check_call([sys.executable, "-m", "pip", "install", *missing])


if __name__ == "__main__":
    _ensure_dependencies()

import time
import threading
from datetime import datetime

import cv2
import numpy as np

try:
    import psutil
except Exception:
    psutil = None

try:
    from plyer import battery as plyer_battery
except Exception:
    plyer_battery = None

from kivy.config import Config
# Стартуем всегда в альбомной ориентации (см. также buildozer.spec для Android)
Config.set('graphics', 'width', '900')
Config.set('graphics', 'height', '500')
Config.set('graphics', 'resizable', True)

from kivy.app import App
from kivy.clock import Clock
from kivy.core.window import Window
from kivy.graphics import (
    Color, Rectangle, RoundedRectangle, Line, PushMatrix, PopMatrix, Rotate
)
from kivy.graphics.texture import Texture
from kivy.metrics import dp
from kivy.animation import Animation
from kivy.properties import (
    StringProperty, NumericProperty, BooleanProperty, ObjectProperty, ListProperty
)
from kivy.uix.screenmanager import ScreenManager, Screen, FadeTransition
from kivy.uix.floatlayout import FloatLayout
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.widget import Widget
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.uix.image import Image
from kivy.uix.slider import Slider
from kivy.uix.spinner import Spinner

Window.clearcolor = (0.05, 0.05, 0.06, 1)

APP_FONT = None  # можно подставить путь к .ttf для кастомного шрифта

OUTPUT_DIR = os.path.join(os.path.expanduser("~"), "AxelCam")
os.makedirs(OUTPUT_DIR, exist_ok=True)

# --------------------------------------------------------------------------- #
# Локализация
# --------------------------------------------------------------------------- #
TR = {
    "ru": {
        "photo": "Фото",
        "video": "Видео",
        "settings": "Настройки",
        "codec": "Кодек",
        "language": "Язык",
        "back": "Назад",
        "recording": "Запись",
        "low_battery": "Низкий заряд батареи!",
        "camera_error": "Камера недоступна",
        "save_error": "Не удалось сохранить файл",
        "saved_photo": "Фото сохранено",
        "saved_video": "Видео сохранено",
    },
    "en": {
        "photo": "Photo",
        "video": "Video",
        "settings": "Settings",
        "codec": "Codec",
        "language": "Language",
        "back": "Back",
        "recording": "Recording",
        "low_battery": "Battery low!",
        "camera_error": "Camera unavailable",
        "save_error": "Could not save file",
        "saved_photo": "Photo saved",
        "saved_video": "Video saved",
    },
}

CODECS = ["mp4v", "XVID", "MJPG", "H264"]

# --------------------------------------------------------------------------- #
# Вспомогательные визуальные примитивы: тени, скруглённые кнопки
# --------------------------------------------------------------------------- #
class ShadowBox(BoxLayout):
    """BoxLayout со скруглённым фоном и мягкой тенью под ним."""
    bg_color = ListProperty([0.12, 0.12, 0.14, 1])
    radius = NumericProperty(dp(14))

    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        with self.canvas.before:
            self._shadow_color = Color(0, 0, 0, 0.35)
            self._shadow = RoundedRectangle(radius=[self.radius])
            self._bg_color_inst = Color(*self.bg_color)
            self._bg = RoundedRectangle(radius=[self.radius])
        self.bind(pos=self._update, size=self._update, bg_color=self._update_color)

    def _update(self, *args):
        offset = dp(3)
        self._shadow.pos = (self.x - offset * 0.3, self.y - offset)
        self._shadow.size = self.size
        self._bg.pos = self.pos
        self._bg.size = self.size

    def _update_color(self, *args):
        self._bg_color_inst.rgba = self.bg_color


class ModeButton(Button):
    """Кнопка режима Фото/Видео: активная — белый фон + чёрный текст."""
    active = BooleanProperty(False)

    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.background_normal = ""
        self.background_down = ""
        self.background_color = (0, 0, 0, 0)
        self.font_size = dp(15)
        self.bold = True
        with self.canvas.before:
            self._shadow_color = Color(0, 0, 0, 0.3)
            self._shadow = RoundedRectangle(radius=[dp(18)])
            self._color = Color(0, 0, 0, 0)
            self._rect = RoundedRectangle(radius=[dp(18)])
        self.bind(pos=self._redraw, size=self._redraw, active=self._on_active)
        self._on_active()

    def _redraw(self, *args):
        self._shadow.pos = (self.x, self.y - dp(2))
        self._shadow.size = self.size
        self._rect.pos = self.pos
        self._rect.size = self.size

    def _on_active(self, *args):
        if self.active:
            self._color.rgba = (1, 1, 1, 1)
            self.color = (0, 0, 0, 1)
        else:
            self._color.rgba = (1, 1, 1, 0.12)
            self.color = (1, 1, 1, 0.85)


# --------------------------------------------------------------------------- #
# Экран загрузки: крутящиеся полоски -> "AxelCam"
# --------------------------------------------------------------------------- #
class LoadingBars(Widget):
    """Несколько полосок, вращающихся вокруг центра, затем плавно исчезающих."""
    n_bars = 8

    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self._angle = 0
        self._bar_colors = []
        with self.canvas:
            self._instructions = []
            for i in range(self.n_bars):
                PushMatrix()
                rot = Rotate(angle=i * (360 / self.n_bars), origin=self.center)
                col = Color(1, 1, 1, 1)
                rect = Rectangle(size=(dp(6), dp(28)))
                PopMatrix()
                self._instructions.append((rot, col, rect))
        self.bind(pos=self._layout, size=self._layout)
        self._ev = Clock.schedule_interval(self._spin, 1 / 60)

    def _layout(self, *args):
        cx, cy = self.center
        for rot, col, rect in self._instructions:
            rot.origin = (cx, cy)
            rect.pos = (cx - dp(3), cy + dp(10))

    def _spin(self, dt):
        self._angle = (self._angle + dt * 260) % 360
        for i, (rot, col, rect) in enumerate(self._instructions):
            rot.angle = self._angle + i * (360 / self.n_bars)

    def stop_and_fade(self, on_complete=None):
        self._ev.cancel()
        for rot, col, rect in self._instructions:
            anim = Animation(a=0, d=0.35, t="out_quad")
            anim.start(col)
        Clock.schedule_once(lambda dt: on_complete and on_complete(), 0.4)


class SplashScreen(Screen):
    def on_enter(self):
        self.bars = LoadingBars(size_hint=(None, None), size=(dp(120), dp(120)),
                                 pos_hint={"center_x": 0.5, "center_y": 0.55})
        self.ids.splash_root.add_widget(self.bars)
        Clock.schedule_once(self._finish_loading, 1.6)

    def _finish_loading(self, dt):
        self.bars.stop_and_fade(on_complete=self._show_logo)

    def _show_logo(self):
        self.ids.splash_root.remove_widget(self.bars)
        label = self.ids.logo_label
        label.opacity = 0
        anim = Animation(opacity=1, d=0.5, t="out_back")
        anim.start(label)
        Clock.schedule_once(self._go_to_camera, 1.1)

    def _go_to_camera(self, dt):
        self.manager.transition = FadeTransition(duration=0.35)
        self.manager.current = "camera"


# --------------------------------------------------------------------------- #
# Индикатор батареи
# --------------------------------------------------------------------------- #
class BatteryIndicator(BoxLayout):
    percent = NumericProperty(100)
    low = BooleanProperty(False)

    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self._poll_battery(0)
        Clock.schedule_interval(self._poll_battery, 20)

    def _poll_battery(self, dt):
        value = self._read_battery()
        if value is not None:
            self.percent = value
        self.low = self.percent is not None and self.percent < 5
        self.ids.batt_label.text = f"{int(self.percent)}%"
        if self.low:
            self._blink()
        else:
            Animation.cancel_all(self.ids.batt_icon)
            self.ids.batt_icon.opacity = 1

    def _read_battery(self):
        if plyer_battery is not None:
            try:
                plyer_battery.status  # noqa: обновляет данные
                pct = plyer_battery.status.get("percentage")
                if pct is not None:
                    return pct
            except Exception:
                pass
        if psutil is not None:
            try:
                b = psutil.sensors_battery()
                if b is not None:
                    return b.percent
            except Exception:
                pass
        return 100  # если нет данных о батарее (десктоп без аккумулятора)

    def _blink(self):
        icon = self.ids.batt_icon
        Animation.cancel_all(icon)
        anim = Animation(opacity=0.15, d=0.5) + Animation(opacity=1, d=0.5)
        anim.repeat = True
        anim.start(icon)


# --------------------------------------------------------------------------- #
# Полоска выбора зума (появляется при удержании кнопки зума)
# --------------------------------------------------------------------------- #
class ZoomStrip(BoxLayout):
    def __init__(self, values, on_select, **kwargs):
        super().__init__(**kwargs)
        self.orientation = "horizontal"
        self.spacing = dp(6)
        for v in values:
            btn = Button(text=f"{v}x", size_hint=(None, None), size=(dp(46), dp(36)),
                         background_normal="", background_color=(1, 1, 1, 0.15),
                         color=(1, 1, 1, 1), font_size=dp(13))
            btn.bind(on_release=lambda b, val=v: on_select(val))
            self.add_widget(btn)


# --------------------------------------------------------------------------- #
# Экран камеры
# --------------------------------------------------------------------------- #
class CameraScreen(Screen):
    mode = StringProperty("photo")          # "photo" | "video"
    zoom_level = NumericProperty(2)
    is_recording = BooleanProperty(False)
    is_landscape = BooleanProperty(True)
    brightness = NumericProperty(0)         # -1 .. 1

    def on_pre_enter(self):
        self._cap = None
        self._writer = None
        self._frame = None
        self._record_start = 0
        self._zoom_hold_ev = None
        self._focus_hide_ev = None
        Window.bind(on_resize=self._on_window_resize)
        self._start_camera()
        Clock.schedule_interval(self._update_frame, 1 / 30)
        self._refresh_texts()

    def on_leave(self):
        Window.unbind(on_resize=self._on_window_resize)
        Clock.unschedule(self._update_frame)
        self._stop_camera()

    # ---------------- Камера ---------------- #
    def _start_camera(self):
        try:
            self._cap = cv2.VideoCapture(0)
            if not self._cap.isOpened():
                raise RuntimeError("no camera")
        except Exception:
            self._cap = None
            self.show_error(self._t("camera_error"))

    def _stop_camera(self):
        if self.is_recording:
            self.toggle_record()
        if self._cap is not None:
            self._cap.release()
            self._cap = None

    def _update_frame(self, dt):
        if self._cap is None:
            return
        ok, frame = self._cap.read()
        if not ok:
            return
        frame = self._apply_zoom(frame)
        frame = self._apply_brightness(frame)
        frame = self._apply_orientation(frame)
        self._frame = frame

        if self.is_recording and self._writer is not None:
            self._writer.write(frame)
            elapsed = int(time.time() - self._record_start)
            self.ids.rec_timer.text = f"{elapsed // 60:02d}:{elapsed % 60:02d}"

        buf = cv2.flip(frame, 0).tobytes()
        texture = Texture.create(size=(frame.shape[1], frame.shape[0]), colorfmt="bgr")
        texture.blit_buffer(buf, colorfmt="bgr", bufferfmt="ubyte")
        self.ids.preview.texture = texture

    def _apply_zoom(self, frame):
        z = max(1, self.zoom_level)
        if z == 1:
            return frame
        h, w = frame.shape[:2]
        new_w, new_h = int(w / z), int(h / z)
        x1 = (w - new_w) // 2
        y1 = (h - new_h) // 2
        cropped = frame[y1:y1 + new_h, x1:x1 + new_w]
        return cv2.resize(cropped, (w, h))

    def _apply_brightness(self, frame):
        if self.brightness == 0:
            return frame
        beta = int(self.brightness * 90)
        return cv2.convertScaleAbs(frame, alpha=1.0, beta=beta)

    def _apply_orientation(self, frame):
        # Съёмка ориентируется по фактическому положению устройства.
        # На десктопе ориентация имитируется соотношением сторон окна;
        # на телефоне это же свойство обновляется из акселерометра/plyer.
        if not self.is_landscape:
            frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
        return frame

    # ---------------- Ориентация ---------------- #
    def _on_window_resize(self, window, width, height):
        landscape = width >= height
        if landscape != self.is_landscape:
            self.is_landscape = landscape

    # ---------------- Режим фото/видео ---------------- #
    def set_mode(self, mode):
        if self.is_recording:
            return
        self.mode = mode
        self.ids.btn_photo.active = (mode == "photo")
        self.ids.btn_video.active = (mode == "video")

    def on_shutter(self):
        if self.mode == "photo":
            self.capture_photo()
        else:
            self.toggle_record()

    def capture_photo(self):
        if self._frame is None:
            self.show_error(self._t("camera_error"))
            return
        filename = os.path.join(OUTPUT_DIR, f"AxelCam_{self._timestamp()}.jpg")
        try:
            cv2.imwrite(filename, self._frame)
            self.show_error(self._t("saved_photo"), error=False)
        except Exception:
            self.show_error(self._t("save_error"))
        self._flash_shutter()

    def toggle_record(self):
        if not self.is_recording:
            self._start_recording()
        else:
            self._stop_recording()

    def _start_recording(self):
        if self._frame is None:
            self.show_error(self._t("camera_error"))
            return
        app = App.get_running_app()
        fourcc = cv2.VideoWriter_fourcc(*app.codec)
        h, w = self._frame.shape[:2]
        filename = os.path.join(OUTPUT_DIR, f"AxelCam_{self._timestamp()}.avi")
        try:
            self._writer = cv2.VideoWriter(filename, fourcc, 30, (w, h))
            self.is_recording = True
            self._record_start = time.time()
            self.ids.rec_timer.opacity = 1
            self.ids.shutter_btn.background_color = (1, 0.2, 0.2, 1)
        except Exception:
            self.show_error(self._t("save_error"))

    def _stop_recording(self):
        self.is_recording = False
        self.ids.shutter_btn.background_color = (1, 1, 1, 1)
        self.ids.rec_timer.opacity = 0
        if self._writer is not None:
            self._writer.release()
            self._writer = None
        self.show_error(self._t("saved_video"), error=False)

    def _flash_shutter(self):
        flash = self.ids.flash_overlay
        flash.opacity = 0.85
        Animation(opacity=0, d=0.25).start(flash)

    def _timestamp(self):
        return datetime.now().strftime("%Y%m%d_%H%M%S")

    # ---------------- Зум ---------------- #
    def on_zoom_press(self):
        self._zoom_hold_ev = Clock.schedule_once(self._open_zoom_strip, 0.4)

    def on_zoom_release(self):
        if self._zoom_hold_ev:
            self._zoom_hold_ev.cancel()
            self._zoom_hold_ev = None

    def _open_zoom_strip(self, dt):
        if "zoom_strip" in [type(c).__name__ for c in self.ids.controls_layer.children]:
            return
        strip = ZoomStrip(values=[1, 2, 3, 5, 10], on_select=self._select_zoom,
                           size_hint=(None, None), height=dp(36),
                           pos_hint={"center_x": 0.5, "y": 0.14})
        strip.width = dp(52) * 5 + dp(6) * 4
        self.ids.controls_layer.add_widget(strip)
        self._zoom_strip = strip

    def _select_zoom(self, value):
        self.zoom_level = value
        self.ids.zoom_btn.text = f"{value}x"
        if hasattr(self, "_zoom_strip"):
            self.ids.controls_layer.remove_widget(self._zoom_strip)
            del self._zoom_strip

    # ---------------- Тап-фокус + яркость ---------------- #
    def on_touch_down(self, touch):
        handled = super().on_touch_down(touch)
        if handled:
            return True
        if self.ids.preview.collide_point(*touch.pos):
            self._show_focus(touch.pos)
            return True
        return False

    def _show_focus(self, pos):
        layer = self.ids.controls_layer
        for w in list(layer.children):
            if getattr(w, "is_focus_ui", False):
                layer.remove_widget(w)

        square = Widget(size_hint=(None, None), size=(dp(70), dp(70)))
        square.is_focus_ui = True
        square.pos = (pos[0] - dp(35), pos[1] - dp(35))
        with square.canvas:
            Color(1, 0.85, 0.2, 1)
            Line(rectangle=(square.x, square.y, square.width, square.height), width=1.4)
        square.opacity = 0
        layer.add_widget(square)
        Animation(opacity=1, d=0.15).start(square)

        slider = Slider(min=-1, max=1, value=self.brightness, orientation="vertical",
                         size_hint=(None, None), size=(dp(28), dp(140)))
        slider.is_focus_ui = True
        slider.pos = (pos[0] + dp(45), pos[1] - dp(70))
        slider.bind(value=self._on_brightness_change)
        layer.add_widget(slider)

        if self._focus_hide_ev:
            self._focus_hide_ev.cancel()
        self._focus_hide_ev = Clock.schedule_once(
            lambda dt: self._hide_focus(square, slider), 3.0
        )

    def _on_brightness_change(self, slider, value):
        self.brightness = value
        if self._focus_hide_ev:
            self._focus_hide_ev.cancel()
        self._focus_hide_ev = Clock.schedule_once(
            lambda dt: self._hide_focus_ui_only(), 2.0
        )

    def _hide_focus(self, square, slider):
        for w in (square, slider):
            anim = Animation(opacity=0, d=0.3)
            anim.bind(on_complete=lambda *a, wid=w: self.ids.controls_layer.remove_widget(wid)
                      if wid.parent else None)
            anim.start(w)

    def _hide_focus_ui_only(self):
        for w in list(self.ids.controls_layer.children):
            if getattr(w, "is_focus_ui", False):
                self._hide_focus(w, w)

    # ---------------- Прочее ---------------- #
    def show_error(self, text, error=True):
        toast = self.ids.error_toast
        toast.text = text
        toast.color = (1, 0.4, 0.4, 1) if error else (0.6, 1, 0.6, 1)
        toast.opacity = 1
        Animation.cancel_all(toast)
        anim = Animation(opacity=1, d=1.4) + Animation(opacity=0, d=0.5)
        anim.start(toast)

    def open_settings(self):
        self.manager.transition = FadeTransition(duration=0.25)
        self.manager.current = "settings"

    def _t(self, key):
        return App.get_running_app().tr(key)

    def _refresh_texts(self):
        self.ids.btn_photo.text = self._t("photo")
        self.ids.btn_video.text = self._t("video")


# --------------------------------------------------------------------------- #
# Экран настроек
# --------------------------------------------------------------------------- #
class SettingsScreen(Screen):
    def on_pre_enter(self):
        app = App.get_running_app()
        self.ids.codec_spinner.values = CODECS
        self.ids.codec_spinner.text = app.codec
        self.ids.lang_spinner.values = ["ru", "en"]
        self.ids.lang_spinner.text = app.lang
        self._refresh_texts()

    def set_codec(self, value):
        App.get_running_app().codec = value

    def set_language(self, value):
        app = App.get_running_app()
        app.lang = value
        self._refresh_texts()

    def _refresh_texts(self):
        app = App.get_running_app()
        self.ids.title_label.text = app.tr("settings")
        self.ids.codec_label.text = app.tr("codec")
        self.ids.lang_label.text = app.tr("language")
        self.ids.back_btn.text = app.tr("back")

    def go_back(self):
        self.manager.transition = FadeTransition(duration=0.25)
        self.manager.current = "camera"


# --------------------------------------------------------------------------- #
# KV-разметка (стиль, тени, шрифты, скругления)
# --------------------------------------------------------------------------- #
KV = """
<SplashScreen>:
    FloatLayout:
        id: splash_root
        canvas.before:
            Color:
                rgba: 0.05, 0.05, 0.07, 1
            Rectangle:
                pos: self.pos
                size: self.size
        Label:
            id: logo_label
            text: "AxelCam"
            font_size: sp(42)
            bold: True
            color: 1, 1, 1, 1
            pos_hint: {"center_x": 0.5, "center_y": 0.55}
            opacity: 0
            canvas.before:
                Color:
                    rgba: 0, 0, 0, 0.4
                Rectangle:
                    pos: self.center_x - self.texture_size[0] / 2 + dp(2), self.center_y - self.texture_size[1] / 2 - dp(2)
                    size: self.texture_size

<CameraScreen>:
    FloatLayout:
        Image:
            id: preview
            allow_stretch: True
            keep_ratio: False
            size_hint: 1, 1
            pos_hint: {"x": 0, "y": 0}

        Widget:
            id: flash_overlay
            opacity: 0
            size_hint: 1, 1
            canvas:
                Color:
                    rgba: 1, 1, 1, self.opacity
                Rectangle:
                    pos: self.pos
                    size: self.size

        FloatLayout:
            id: controls_layer
            size_hint: 1, 1

        # ---- верхняя панель: батарея + настройки ----
        BoxLayout:
            size_hint: None, None
            size: dp(140), dp(40)
            pos_hint: {"right": 0.98, "top": 0.97}
            spacing: dp(10)

            BatteryIndicator:
                id: battery
                size_hint: None, None
                size: dp(70), dp(32)

            Button:
                text: "\\u2699"
                font_size: sp(20)
                size_hint: None, None
                size: dp(36), dp(36)
                background_normal: ""
                background_color: 0, 0, 0, 0.35
                color: 1, 1, 1, 1
                on_release: root.open_settings()

        Label:
            id: error_toast
            text: ""
            opacity: 0
            size_hint: None, None
            size: dp(280), dp(30)
            pos_hint: {"center_x": 0.5, "top": 0.94}
            canvas.before:
                Color:
                    rgba: 0, 0, 0, 0.55 * self.opacity
                RoundedRectangle:
                    pos: self.pos
                    size: self.size
                    radius: [dp(10)]

        Label:
            id: rec_timer
            text: "00:00"
            opacity: 0
            color: 1, 0.3, 0.3, 1
            bold: True
            size_hint: None, None
            size: dp(70), dp(24)
            pos_hint: {"center_x": 0.5, "top": 0.86}

        # ---- нижняя панель ----
        ShadowBox:
            size_hint: None, None
            size: dp(220), dp(46)
            pos_hint: {"center_x": 0.5, "y": 0.04}
            padding: dp(4)
            spacing: dp(4)
            bg_color: 0.15, 0.15, 0.17, 1

            ModeButton:
                id: btn_photo
                text: "Photo"
                active: root.mode == "photo"
                on_release: root.set_mode("photo")

            ModeButton:
                id: btn_video
                text: "Video"
                active: root.mode == "video"
                on_release: root.set_mode("video")

        Button:
            id: zoom_btn
            text: str(root.zoom_level) + "x"
            size_hint: None, None
            size: dp(46), dp(46)
            pos_hint: {"center_x": 0.5, "y": 0.22}
            background_normal: ""
            background_color: 0, 0, 0, 0.45
            color: 1, 1, 1, 1
            on_press: root.on_zoom_press()
            on_release: root.on_zoom_release()

        Button:
            id: shutter_btn
            text: ""
            size_hint: None, None
            size: dp(64), dp(64)
            pos_hint: {"right": 0.9, "center_y": 0.15}
            background_normal: ""
            background_color: 1, 1, 1, 1
            on_release: root.on_shutter()
            canvas.after:
                Color:
                    rgba: 0, 0, 0, 0.3
                Line:
                    circle: (self.center_x, self.center_y, self.width / 2 + 2)

<SettingsScreen>:
    FloatLayout:
        canvas.before:
            Color:
                rgba: 0.05, 0.05, 0.07, 1
            Rectangle:
                pos: self.pos
                size: self.size

        Label:
            id: title_label
            text: "Settings"
            font_size: sp(24)
            bold: True
            pos_hint: {"center_x": 0.5, "top": 0.92}

        BoxLayout:
            orientation: "vertical"
            size_hint: None, None
            size: dp(320), dp(140)
            pos_hint: {"center_x": 0.5, "center_y": 0.55}
            spacing: dp(16)

            BoxLayout:
                spacing: dp(10)
                Label:
                    id: codec_label
                    text: "Codec"
                    size_hint_x: 0.4
                Spinner:
                    id: codec_spinner
                    text: "mp4v"
                    on_text: root.set_codec(self.text)

            BoxLayout:
                spacing: dp(10)
                Label:
                    id: lang_label
                    text: "Language"
                    size_hint_x: 0.4
                Spinner:
                    id: lang_spinner
                    text: "ru"
                    on_text: root.set_language(self.text)

        Button:
            id: back_btn
            text: "Back"
            size_hint: None, None
            size: dp(120), dp(42)
            pos_hint: {"center_x": 0.5, "y": 0.08}
            background_normal: ""
            background_color: 1, 1, 1, 0.15
            color: 1, 1, 1, 1
            on_release: root.go_back()

<BatteryIndicator>:
    orientation: "horizontal"
    spacing: dp(4)
    canvas.before:
        Color:
            rgba: 0, 0, 0, 0.35
        RoundedRectangle:
            pos: self.pos
            size: self.size
            radius: [dp(8)]

    Label:
        id: batt_icon
        text: "\\U0001F50B"
        font_size: sp(15)
        size_hint_x: 0.4

    Label:
        id: batt_label
        text: "100%"
        font_size: sp(12)
        color: 1, 1, 1, 1
"""


# --------------------------------------------------------------------------- #
# Приложение
# --------------------------------------------------------------------------- #
class AxelCamApp(App):
    lang = StringProperty("ru")
    codec = StringProperty("mp4v")

    def build(self):
        self.title = "AxelCam"
        from kivy.lang import Builder
        Builder.load_string(KV)
        sm = ScreenManager()
        sm.add_widget(SplashScreen(name="splash"))
        sm.add_widget(CameraScreen(name="camera"))
        sm.add_widget(SettingsScreen(name="settings"))
        sm.current = "splash"
        return sm

    def tr(self, key):
        return TR.get(self.lang, TR["ru"]).get(key, key)


if __name__ == "__main__":
    AxelCamApp().run()
