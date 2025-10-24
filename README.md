# 7homework
import java.util.*;


interface Command {
    void execute();
    void undo();
}


class Light {
    void turnOn() { System.out.println("Свет включен"); }
    void turnOff() { System.out.println("Свет выключен"); }
}

class Door {
    void open() { System.out.println("Дверь открыта"); }
    void close() { System.out.println("Дверь закрыта"); }
}

class Thermostat {
    void increaseTemp() { System.out.println("Температура увеличена"); }
    void decreaseTemp() { System.out.println("Температура уменьшена"); }
}

class TV {
    void turnOn() { System.out.println("Телевизор включен"); }
    void turnOff() { System.out.println("Телевизор выключен"); }
}


class LightOnCommand implements Command {
    private Light light;
    LightOnCommand(Light light) { this.light = light; }
    public void execute() { light.turnOn(); }
    public void undo() { light.turnOff(); }
}

class LightOffCommand implements Command {
    private Light light;
    LightOffCommand(Light light) { this.light = light; }
    public void execute() { light.turnOff(); }
    public void undo() { light.turnOn(); }
}

class DoorOpenCommand implements Command {
    private Door door;
    DoorOpenCommand(Door door) { this.door = door; }
    public void execute() { door.open(); }
    public void undo() { door.close(); }
}

class DoorCloseCommand implements Command {
    private Door door;
    DoorCloseCommand(Door door) { this.door = door; }
    public void execute() { door.close(); }
    public void undo() { door.open(); }
}

class TempIncreaseCommand implements Command {
    private Thermostat thermostat;
    TempIncreaseCommand(Thermostat t) { this.thermostat = t; }
    public void execute() { thermostat.increaseTemp(); }
    public void undo() { thermostat.decreaseTemp(); }
}

class TempDecreaseCommand implements Command {
    private Thermostat thermostat;
    TempDecreaseCommand(Thermostat t) { this.thermostat = t; }
    public void execute() { thermostat.decreaseTemp(); }
    public void undo() { thermostat.increaseTemp(); }
}

class TVOnCommand implements Command {
    private TV tv;
    TVOnCommand(TV tv) { this.tv = tv; }
    public void execute() { tv.turnOn(); }
    public void undo() { tv.turnOff(); }
}

class TVOffCommand implements Command {
    private TV tv;
    TVOffCommand(TV tv) { this.tv = tv; }
    public void execute() { tv.turnOff(); }
    public void undo() { tv.turnOn(); }
}


class RemoteControl {
    private Stack<Command> history = new Stack<>();

    void executeCommand(Command command) {
        command.execute();
        history.push(command);
    }

    void undoLast() {
        if (history.isEmpty()) {
            System.out.println("Нет команд для отмены");
            return;
        }
        Command last = history.pop();
        last.undo();
    }
}


public class CommandPattern {
    public static void main(String[] args) {
        Light light = new Light();
        Door door = new Door();
        Thermostat t = new Thermostat();
        TV tv = new TV();

        RemoteControl remote = new RemoteControl();

        remote.executeCommand(new LightOnCommand(light));
        remote.executeCommand(new DoorOpenCommand(door));
        remote.executeCommand(new TempIncreaseCommand(t));
        remote.executeCommand(new TVOnCommand(tv));

        System.out.println("\n--- Отмена ---");
        remote.undoLast();
        remote.undoLast();
        remote.undoLast();
        remote.undoLast();
        remote.undoLast();
    }
}


import java.util.ArrayList;
import java.util.List;


interface Mediator {
    void showMessage(User user, String message);
    void addUser(User user);
}


class ChatRoom implements Mediator {
    private List<User> users = new ArrayList<>();

    public void addUser(User user) {
        users.add(user);
        System.out.println(user.getName() + " присоединился к чату");
    }

    public void showMessage(User sender, String message) {
        if (!users.contains(sender)) {
            System.out.println(sender.getName() + " не является участником чата!");
            return;
        }
        for (User u : users) {
            if (u != sender) {
                System.out.println(sender.getName() + " -> " + u.getName() + ": " + message);
            }
        }
    }
}


class User {
    private String name;
    private Mediator mediator;

    public User(String name, Mediator mediator) {
        this.name = name;
        this.mediator = mediator;
    }

    public String getName() {
        return name;
    }

    public void send(String message) {
        mediator.showMessage(this, message);
    }
}


public class MediatorPattern{
    public static void main(String[] args) {
        ChatRoom chat = new ChatRoom();

        User u1 = new User("Ереке", chat);
        User u2 = new User("Айгерим", chat);
        User u3 = new User("Нуржан", chat);

        chat.addUser(u1);
        chat.addUser(u2);
        chat.addUser(u3);

        System.out.println("\n--- Сообщения ---");
        u1.send("Сәлем, бәріңізге!");
        u2.send("Сәлем, Ереке!");
        u3.send("Қалың қалай?");
    }
}


import java.util.Scanner;

abstract class Beverage {
    final void prepareRecipe() {
        boilWater();
        brew();
        pourInCup();
        if (customerWantsCondiments()) {
            addCondiments();
        }
    }

    void boilWater() {
        System.out.println("Кипятим воду");
    }

    void pourInCup() {
        System.out.println("Наливаем в чашку");
    }

    abstract void brew();
    abstract void addCondiments();

    boolean customerWantsCondiments() {
        Scanner sc = new Scanner(System.in);
        System.out.print("Хотите добавить ингредиенты? (y/n): ");
        String ans = sc.nextLine().toLowerCase();
        return ans.equals("y");
    }
}

class Tea extends Beverage {
    void brew() { System.out.println("Завариваем чай"); }
    void addCondiments() { System.out.println("Добавляем лимон"); }
}

class Coffee extends Beverage {
    void brew() { System.out.println("Завариваем кофе"); }
    void addCondiments() { System.out.println("Добавляем сахар и молоко"); }
}

class HotChocolate extends Beverage {
    void brew() { System.out.println("Растапливаем шоколад"); }
    void addCondiments() { System.out.println("Добавляем сливки и маршмеллоу"); }
}

public class TemplateMethod {
    public static void main(String[] args) {
        System.out.println("=== Приготовим чай ===");
        Beverage tea = new Tea();
        tea.prepareRecipe();

        System.out.println("\n=== Приготовим кофе ===");
        Beverage coffee = new Coffee();
        coffee.prepareRecipe();

        System.out.println("\n=== Приготовим горячий шоколад ===");
        Beverage choco = new HotChocolate();
        choco.prepareRecipe();
    }
}
