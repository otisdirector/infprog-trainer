# Пример: ДЗ6, блок 1 «Банк» — решение в рамках пройденного

> Источник: github.com/otisdirector/Mukhamadeev_11-605_Homework, ветка `hw_6.1`. Это решение студента той же группы, а не эталон преподавателя: ошибки в нём есть, они разобраны ниже. Компилируется и запускается (`javac *.java && java Main`).
>
> **Как использовать:** это образец того, какими средствами решать такие задачи на этом этапе курса (массив вместо `ArrayList`, приватные поля, проверки до изменения баланса). Главное, что он показывает: `ArrayList` не используем, обходимся массивом со счётчиком. Это ориентир по приёмам, а не код для копирования.

## Что здесь сделано правильно и стоит повторять

- **Хранилище — массив + счётчик**, без `ArrayList`: `BankAccount[] accounts = new BankAccount[100]` и `nextNum`. При заполнении массива создаётся новый в 2 раза больше и данные копируются циклом.
- **Уникальные номера** берутся из счётчика `nextNum`, так что повторов нет.
- **Поля `private`**, у владельца и номера стоит `final`, поэтому после открытия счёта их не поменять.
- **Деньги в `long`**, в целых рублях, без `double`.
- **Все проверки до изменения**: сумма > 0, счёт существует, хватает денег, перевод не самому себе. Только после этого меняется баланс. Поэтому перевод атомарен: не бывает «списали, но не зачислили».
- **Отклонённые операции тоже пишутся в историю**, с причиной, а баланс при этом не меняется.
- **Операция — отдельный класс `PaymentOperation`** со всеми полями только для чтения: тип, сумма, от кого, кому, успех, причина.

## Что стоит поправить (разбирать со студентом как типичные ошибки)

1. **`findAccount` ловит `NullPointerException`.** Цикл идёт до `nextNum`, поэтому `null` там не встретится, и `try-catch` не нужен. Ловить `NullPointerException` вообще плохая практика: правильно проверять `if (acc == null)`.
2. **`getHistory()` и `getUsers()` отдают внутренний массив.** Внешний код может сделать `bank.getUsers()[0] = null` и сломать банк, то есть инкапсуляция нарушена. Лучше возвращать новый массив ровно из `nextId`/`nextNum` элементов. Тогда и в `main` не нужно пропускать `null`.
3. **`setBalance` без модификатора (package-private)** задуман как защита, но все классы лежат в одном пакете по умолчанию. Значит, `Main` и будущий магазин могут вызвать `setBalance` напрямую, а ДЗ6 это запрещает («магазин не должен самостоятельно менять число в поле баланса»). Варианты: вынести банк в отдельный пакет (`bank`), как на паре сделаны пакеты `model`/`main`, или заменить сеттер на методы счёта `deposit`/`withdraw` с проверками.
4. **В `PaymentOperation` разный стиль доступа:** часть полей `public final`, у `id` нет геттера, а для `success` геттер есть. Лучше сделать всё `private final` и добавить геттеры.
5. **Магическое `-1`** для «нет счёта» лучше вынести в константу `NO_ACCOUNT`.
6. **Причины отказа слишком общие** («Неверный счёт или сумма»). Банку полезнее различать «счёт не найден» и «сумма должна быть > 0».
7. **Git:** по ТЗ нужны ветки `hw_6_bank` и `hw_6_shop`, а здесь ветка называется `hw_6.1`. Для ДЗ7 ветка `hw_7_bank` создаётся от `hw_6_shop`.

## Код

### BankAccount.java

```java
public class BankAccount {
    private final String owner;
    private final int num;
    private long balance;

    BankAccount(String owner, int num, long balance) {
        this.owner = owner;
        this.num = num;
        this.balance = balance;
    }

    public String getOwner() {
        return owner;
    }

    public int getNum() {
        return num;
    }

    public long getBalance() {
        return balance;
    }

    void setBalance(long balance) {
        if (balance >= 0) {
            this.balance = balance;
        } else {
            throw new IllegalArgumentException("Баланс не может быть отрицательным");
        }

    }

    public String toString() {
        return "Владелец: " + owner + ", Айди: " + num + ", Баланс: " + balance ;
    }
}
```

### PaymentOperation.java

```java
public class PaymentOperation {
    public final String type;
    private final int id;
    public final long sum;
    public final int from;
    public final int to;
    public final boolean success;
    public final String reason;

    PaymentOperation(String type, int id, long sum, int from, int to,
                     boolean success, String reason) {
        this.type = type;
        this.id = id;
        this.sum = sum;
        this.from = from;
        this.to = to;
        this.success = success;
        this.reason = reason;
    }

    public String toString() {
        String res;
        if (success) {
            res = "Успешно";
        } else {
            res = "Отклонено: " + reason.toLowerCase(java.util.Locale.ROOT);
        }

        String text = type + " " + id + " | Сумма: " + sum + " руб.";
        if (from != -1) {
            text += " | Со счёта: " + from;
        }
        if (to != -1) {
            text += " | На счёт: " + to;
        }
        return text + " | " + res;
    }

    public boolean getSuccess() {
        return this.success;
    }
}
```

### Bank.java

```java
public class Bank {
    private BankAccount[] accounts = new BankAccount[100];
    private PaymentOperation[] history = new PaymentOperation[100];
    private int nextNum = 0;
    private int nextId = 0;

    public BankAccount openAccount(String owner, long balance) {
        if (owner == null || owner.trim().equals("") || balance < 0) {
            System.out.println("Неверные данные счёта");
            return null;
        }

        BankAccount acc = new BankAccount(owner, nextNum, balance);
        

        if (accounts.length == nextNum) {
            BankAccount[] newAccounts = new BankAccount[accounts.length * 2];
            for (int i = 0; i < accounts.length; i++) {
                newAccounts[i] = accounts[i];
            }
            accounts = newAccounts;
        }
        
        accounts[nextNum] = acc;
        nextNum++;
        return acc;
    }

    public BankAccount findAccount(int num) {
        try {
            for (int i = 0; i < nextNum; i++) {
            BankAccount acc = accounts[i];
            if (acc.getNum() == num) {
                return acc;
            }
            }
            
        } catch (NullPointerException exception) {
            System.out.println("Пользователь банка не найден");
            return null;
        }
        return null;
    }

    private void addOperation(String type, long sum, int from, int to,
                                 boolean success, String reason) {
        
        PaymentOperation op = new PaymentOperation(type, nextId, sum, from, to, success, reason);
                                   
        if (history.length == nextId) {                            
            PaymentOperation[] newHistory = new PaymentOperation[history.length * 2];
            for (int i = 0; i < history.length; i++) {
                newHistory[i] = history[i];
            }
            history = newHistory;
        }

        history[nextId] = op;
        nextId++;
    }

    public boolean deposit(int num, long sum) {
        BankAccount acc = findAccount(num);
        if (acc == null || sum <= 0) {
            addOperation("Пополнение", sum, -1, num, false,
                    "Неверный счёт или сумма");
            return false;
        }
        
        acc.setBalance(acc.getBalance() + sum);
        addOperation("Пополнение", sum, -1, num, true, "");
        return true;
    }

    public boolean withdraw(int num, long sum) {
        BankAccount acc = findAccount(num);
        if (acc == null || sum <= 0) {
            addOperation("Снятие", sum, num, -1, false,
                    "Неверный счёт или сумма");
            return false;
        }
        if (sum > acc.getBalance()) {
            addOperation("Снятие", sum, num, -1, false,
                    "Недостаточно денег");
            return false;
        }
        try {
            acc.setBalance(acc.getBalance() - sum);
        } catch (IllegalArgumentException exception) {
            addOperation("Снятие", sum, num, -1, false,
                    "Недостаточно денег");
            return false;
        }
        addOperation("Снятие", sum, num, -1, true, "");
        return true;

    }

    public boolean transfer(int from, int to, long sum) {
        BankAccount a = findAccount(from);
        BankAccount b = findAccount(to);
        if (a == null || b == null || sum <= 0 || from == to) {
            addOperation("Перевод", sum, from, to, false,
                    "Неверные счета или сумма");
            return false;
        }
        if (sum > a.getBalance()) {
            addOperation("Перевод", sum, from, to, false,
                    "Недостаточно денег");
            return false;
        }
        
        long balance1 = a.getBalance() - sum;
        long balance2 = b.getBalance() + sum;

        try {
            a.setBalance(balance1);
        } catch (IllegalArgumentException exception) {
            addOperation("Перевод", sum, from, to, false,
                    "Недостаточно денег");
            return false;
        }
        
        b.setBalance(balance2);
        addOperation("Перевод", sum, from, to, true, "");
        return true;
    }

    public PaymentOperation[] getHistory() {
        return history;
    }
    public BankAccount[] getUsers() {
        return accounts;
    }   

}
```

### Main.java

```java
public class Main {
    public static void main(String[] args) {
        Bank bank = new Bank();
        BankAccount a = bank.openAccount("Карим", 1000);
        BankAccount b = bank.openAccount("Артём", 500);
        BankAccount c = bank.openAccount("Артём2", 0);
        if (a == null || b == null || c == null) {
            return;
        }
        bank.deposit(a.getNum(), 200);
        bank.withdraw(a.getNum(), 100);
        bank.transfer(a.getNum(), b.getNum(), 300);
        bank.transfer(a.getNum(), b.getNum(), 5000);
        bank.transfer(a.getNum(), a.getNum(), 100);
        bank.deposit(b.getNum(), -50);
        bank.withdraw(b.getNum(), -1000);
        bank.transfer(a.getNum(), 999, 100);

        System.out.println(a.getOwner() + ": " + a.getBalance() + " руб.");
        System.out.println(b.getOwner() + ": " + b.getBalance() + " руб.");
        System.out.println("История операций:");
        PaymentOperation[] history = bank.getHistory();
        BankAccount[] accounts = bank.getUsers();
        for (int i = 0; i < history.length; i++) {
            if (history[i] == null) {
                continue;
            }
            PaymentOperation op = history[i];
            System.out.println(op.toString());
        }
        for (int i = 0; i < accounts.length; i++) {
            if (accounts[i] == null) {
                continue;
            }
            BankAccount op = accounts[i];
            System.out.println(op.toString());

        }

        for (int i = 0; i < history.length; i++) {
            if (history[i] == null) {
                continue;
            }


            if (!history[i].getSuccess()) {
                PaymentOperation op = history[i];
                System.out.println(op.toString());
            }
        }
    }
}

```
