# SET412 Command Desing Pattern

**Presented by**
**Engineer**
**Osama Zinhom**

---

## Agenda

*   Intent
*   Problem
*   Solution
*   Structure
*   Case Study
*   Implementation

---

## Intent

*   Command is a behavioral design pattern that turns a request into a stand-alone object that contains all information about the request.
*   This transformation lets you pass requests as a method arguments, delay or queue a request’s execution, and support undoable operations.

---

## Intent

*[Illustration: A cartoon depiction showing a "SAVE" button. An arrow points from the button to a machine processing the request. The request is turned into a packaged object (representing the Command) which crosses a gap to reach the "RECEIVER" on the other side.]*

---

## Problem

*   Imagine You Are Building a Text Editor
*   You need to implement a toolbar with many buttons
    *   Copy, Paste, Undo, Redo, Save, Delete, etc.
*   You created a flexible Button class reusable across:
    *   Toolbar
    *   Dialog boxes
    *   Context menus
    *   Other UI components

**[Diagram: Class Hierarchy]**
*   **Button** (Base Class)
    *   OKButton
    *   CancelButton
    *   ApplyButton
    *   SaveButton
    *   OpenButton
    *   PrintButton

---

## Problem — The Challenge

*   All Buttons Look the Same… But Behave Differently
*   Every button is derived from the same UI class
*   But each must perform a completely different action
    *   Copy text
    *   Paste text
    *   Change font
    *   Select all
*   Where should the *action logic* go?

---

## Problem — Naïve Solution

*   **Add Behavior in Subclasses**
*   Create subclasses like:
    *   CopyButton
    *   PasteButton
    *   SaveButton
    *   UndoButton
*   Each button overrides a method like `onClick()`.

---

## Problem #1: Class Explosion

*   Every new action → new subclass
    *   Toolbar buttons
    *   Context-menu buttons
    *   Dialog buttons
*   Shortcut handlers
*   UI becomes overloaded with subclasses
*   Hard to maintain, hard to navigate

---

## Problem #2: Tight Coupling

*   GUI Becomes Dependent on Business Logic
*   Button subclasses now contain:
    *   Text processing logic
    *   File operations
    *   Editing operations
*   Changing the GUI affects logic
*   Changing logic may break all button subclasses
*   UI and application logic are dangerously tied together.

---

## Problem #3: Code Duplication

*   Same Operation Needed in Multiple Places
    *   Copy operation must be triggered by:
    *   Toolbar button
    *   Context menu
    *   Keyboard shortcut (Ctrl+C)
    *   Maybe a gesture or quick-action button
*   Without Command Pattern, you must either:
    *   Duplicate the copy logic in all these classes, or
    *   Make menus depend on toolbar buttons (very bad design)

---

## Problem #4: Hard to Extend

*   Adding More Interaction Methods Becomes Painful
    *   Add voice commands? → duplicate logic
    *   Add macro recording? → impossible without rewriting code
    *   Add undo/redo? → requires wrapping original actions somehow
*   The system becomes rigid and unscalable.

---

## Problem #5: Root of the Problem

*   Buttons Should Not Contain Application Logic
*   Buttons should ONLY:
    *   Display UI
    *   Detect clicks
*   They should NOT:
    *   Copy text
    *   Paste text
    *   Save files
*   UI = where the request happens
*   Business logic = how the request is done
*   These must be decoupled.

---

## Solution

---

## Separation of Concerns

**Good Software = Clear Separation of Responsibilities**

**Direct GUI → Logic Connection**

*   **GUI layer**
    *   Shows buttons, menus, dialogs
    *   Captures user input
    *   Displays results
*   **Business logic layer**
    *   Performs actual operations
    *   Example:
        *   copy text,
        *   calculate data,
        *   save file

**[Diagram: User Interface vs Business Logic]**
*   **User Interface:**
    *   Button
    *   MenuItem
    *   Shortcut
*   **Business Logic:**
    *   update(2, "John Smith")
    *   update(2, "John Smith")
    *   update(2, "John Smith")

*(Arrows point directly from UI components to the Business Logic server)*

---

## Separation of Concerns

**Good Software = Clear Separation of Responsibilities**

**Direct GUI → Logic Connection**

*   UI must know too much about application logic.
*   Hard to change logic without breaking UI.
*   Hard to reuse functionality in multiple places.
*   Leads to duplicated code across buttons, menus, shortcuts.

**[Diagram: User Interface vs Business Logic]**
*   **User Interface:**
    *   Button
    *   MenuItem
    *   Shortcut
*   **Business Logic:**
    *   update(2, "John Smith")
    *   update(2, "John Smith")
    *   update(2, "John Smith")

*(Arrows point directly from UI components to the Business Logic server)*

---

## Separation of Concerns

**Good Software = Clear Separation of Responsibilities**

**Direct GUI → Logic Connection**

*   Wrap the operation(receiver + method + parameters)
*   Store it inside a Command object
*   Provide a single method:

**[Diagram: Command Pattern Flow]**
*   **User Interface:**
    *   Button
    *   MenuItem
    *   Shortcut
*   **Command Object:**
    *   `Save Command` (Object holding the request)
*   **Business Logic:**
    *   update(2, "John Smith")

*(Arrows point from UI components to the **Save Command** object. The Save Command object then points to the Business Logic server.)*

---

## Solution

*   Request flows through the chain until all handlers have processed it
*   A handler may stop the chain by choosing not to forward the request
*   In the ordering system example:
    *   Each handler performs its check (auth, validation, rate-limit, caching)
    *   Handlers forward the request only if conditions are met

---

## Real-World Analogy

**[Illustration: Three Panel Comic]**

1.  **Panel 1:** A customer sits at a table and makes an order ("steak") to a waiter. The order is a request.
2.  **Panel 2:** The waiter takes the order (the command) on a piece of paper and sticks it on the kitchen window rail. The waiter acts as the Invoker.
3.  **Panel 3:** The chef (Receiver) takes the order slip and performs the cooking (execution of the command).

---

## Structure

**[UML Class Diagram]**

*   **Client**: Creates a ConcreteCommand and sets its Receiver.
    *   Code: `copy = new CopyCommand(editor); button.setCommand(copy);`
*   **Invoker**: Asks the command to carry out the request.
    *   Properties: `- command`
    *   Methods: `+ setCommand(command)`, `+ executeCommand()`
*   **Command** (Interface): Declares an interface for executing an operation.
    *   Methods: `+ execute()`
*   **ConcreteCommand1 / ConcreteCommand2**: Defines a binding between a Receiver object and an action. Implements `execute()`.
    *   Properties: `- receiver`, `- params`
    *   Methods: `+ Command1(receiver, params)`, `+ execute()`
*   **Receiver**: Knows how to perform the operations associated with carrying out a request.
    *   Methods: `+ operation(a,b,c)`

*Relationships:*
*   Client dependency on Receiver.
*   Client dependency on ConcreteCommand.
*   Invoker aggregates Command.
*   ConcreteCommand implements Command.
*   ConcreteCommand associates with Receiver.

---

## Components

*   **Command Interface**
*   **Concrete Command Classes**
    *   Concrete command classes implement the Command interface
*   **Receiver Classes**
    *   The interface declares methods related to processing the requests.
*   **Invoker Class**

---

## Invoker Class

*   The invoker class holds a reference to a Command object and triggers its execution through the execute() method.
*   The invoker doesn't know the specific details of the command or the devices.
*   It simply calls the execute() method on the current command, allowing for flexible and dynamic control over different devices.

---

## Case Study - Home Automation

*   We build a smart-home controller that operates:
    *   **SmartLight**
    *   **AirConditioner**
    *   **SmartDoor**
*   Supported commands:
    *   Turn light on/off
    *   Set AC temperature
    *   Open/close the door
*   All commands conform to the **Command** interface.

---

## Case Study

**[UML Diagram: Home Automation Command Pattern]**

*   **HomeController** (Invoker)
    *   `- command: Command`
    *   `+ setCommand(cmd: Command)`
    *   `+ pressButton()`
*   **Command** (Interface)
    *   `+ execute()`

*   **Concrete Commands** (Implementing Command):
    *   **LightOnCommand**
        *   `- light: SmartLight`
        *   `+ execute()`
    *   **LightOffCommand**
        *   `- light: SmartLight`
        *   `+ execute()`
    *   **AcOnCommand**
        *   `- ac: AirConditioner`
        *   `+ execute()`
    *   **AcOffCommand**
        *   `- ac: AirConditioner`
        *   `+ execute()`
    *   **SetTemperatureCommand**
        *   `- ac: AirConditioner`
        *   `- temperature: int`
        *   `+ execute()`
    *   **OpenDoorCommand**
        *   `- door: SmartDoor`
        *   `+ execute()`
    *   **CloseDoorCommand**
        *   `- door: SmartDoor`
        *   `+ execute()`

*   **Receivers**:
    *   **SmartLight**
        *   `+ switchOn()`
        *   `+ switchOff()`
    *   **AirConditioner**
        *   `+ turnOn()`
        *   `+ turnOff()`
        *   `+ setTemperature(temp: int)`
    *   **SmartDoor**
        *   `+ open()`
        *   `+ close()`

---

## 1. Implement Command

```java
interface Command {
    void execute();
}
```

---

## 2. Implement Receiver 1

```java
class SmartLight {
    public void switchOn() {
        System.out.println("Smart Light: ON");
    }

    public void switchOff() {
        System.out.println("Smart Light: OFF");
    }
}
```

---

## 2. Implement Receiver 2

```java
class AirConditioner {
    public void turnOn() {
        System.out.println("Air Conditioner: ON");
    }

    public void turnOff() {
        System.out.println("Air Conditioner: OFF");
    }

    public void setTemperature(int temp) {
        System.out.println("Air Conditioner: Temperature set to " + temp + "°C");
    }
}
```

---

## 2. Implement Receiver 3

```java
class SmartDoor {
    public void open() {
        System.out.println("Smart Door: OPEN");
    }

    public void close() {
        System.out.println("Smart Door: CLOSED");
    }
}
```

---

## 3. Implement Concrete Commands

```java
class LightOnCommand implements Command {
    private SmartLight light;

    public LightOnCommand(SmartLight light) {
        this.light = light;
    }

    @Override
    public void execute() {
        light.switchOn();
    }
}
```

---

## 3. Implement Concrete Commands

```java
class LightOffCommand implements Command {
    private SmartLight light;

    public LightOffCommand(SmartLight light) {
        this.light = light;
    }

    @Override
    public void execute() {
        light.switchOff();
    }
}
```

---

## 4. Implement AirConditioner Commands

```java
class AcOnCommand implements Command {
    private AirConditioner ac;

    public AcOnCommand(AirConditioner ac) {
        this.ac = ac;
    }

    @Override
    public void execute() {
        ac.turnOn();
    }
}
```

---

## 4. Implement AirConditioner Commands

```java
class AcOffCommand implements Command {
    private AirConditioner ac;

    public AcOffCommand(AirConditioner ac) {
        this.ac = ac;
    }

    @Override
    public void execute() {
        ac.turnOff();
    }
}
```

---

## 4. Implement AirConditioner Commands

```java
class SetTemperatureCommand implements Command {
    private AirConditioner ac;
    private int temperature;

    public SetTemperatureCommand(AirConditioner ac, int temperature) {
        this.ac = ac;
        this.temperature = temperature;
    }

    @Override
    public void execute() {
        ac.setTemperature(temperature);
    }
}
```

---

## 5. Implement SmartDoor Commands

```java
class OpenDoorCommand implements Command {
    private SmartDoor door;

    public OpenDoorCommand(SmartDoor door) {
        this.door = door;
    }

    @Override
    public void execute() {
        door.open();
    }
}
```

---

## 5. Implement SmartDoor Commands

```java
class CloseDoorCommand implements Command {
    private SmartDoor door;

    public CloseDoorCommand(SmartDoor door) {
        this.door = door;
    }

    @Override
    public void execute() {
        door.close();
    }
}
```

---

## 6. Implement Invoker

```java
class HomeController {
    private Command command;

    public void setCommand(Command command) {
        this.command = command;
    }

    public void pressButton() {
        if (command != null) {
            command.execute();
        }
    }
}
```

---

## Implementation-client code

```java
public class Main {
    public static void main(String[] args) {
        // Create devices
        SmartLight light = new SmartLight();
        AirConditioner ac = new AirConditioner();
        SmartDoor door = new SmartDoor();

        // Create commands
        Command lightOn = new LightOnCommand(light);
        Command lightOff = new LightOffCommand(light);
        Command acOn = new AcOnCommand(ac);
        Command acOff = new AcOffCommand(ac);
        Command setTemp = new SetTemperatureCommand(ac, 22);
```

---

## Implementation-client code

```java
public class Main {
    public static void main(String[] args) {
        .......
        Command openDoor = new OpenDoorCommand(door);
        Command closeDoor = new CloseDoorCommand(door);

        // Invoker
        HomeController controller = new HomeController();

        // Execute commands
        controller.setCommand(lightOn);
        controller.pressButton();
    }
}
```

---

## Thanks