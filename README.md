# Ganesh-Food-Donation

__version__ = "1.0.0"

from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.button import Button


class FoodBridgeApp(App):

    def build(self):
        layout = BoxLayout(
            orientation="vertical",
            padding=30,
            spacing=20
        )

        title = Label(
            text="Welcome to FoodBridge",
            font_size=28
        )

        donate = Button(
            text="Donate Food",
            font_size=20
        )

        receive = Button(
            text="Receive Food",
            font_size=20
        )

        layout.add_widget(title)
        layout.add_widget(donate)
        layout.add_widget(receive)

        return layout


if __name__ == "__main__":
    FoodBridgeApp().run()
