# widget#Ploymorphisms with inheritance
class widget:
    def render(self):
        pass

class Button(widget):
    def render(self):
        print("Rendering a button")

class TextBox(widget):
    def render(self):
        print("Rendering a text box")

widget = [Button(), TextBox()]
for widget in widget:
    widget.render()# outputs "Rendering a button" and "Rendering a text box"
        
