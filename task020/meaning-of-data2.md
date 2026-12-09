1. Первый пример из ооп-попытки написать три-в-ряд. Хотя все было переписано в функциональном стиле, код остался для экспериментов:

В принципе там можно брать практически любую часть кода, но для начала взял попроще. Есть целый ряд действий, которые выполняются с изменением поля. 
И если проверка хода еще может хоть как-то теоретически иметь "пользу" в явной перестановке элемента (например, для анимации), 
то манипуляции с полем включенного в код MoveAdvisor (советника ходов) нам в общем-то совсем ни к чему.  
Было:
```java
public class MoveAdvisor {
    public List<String> findAvailableMoves() {
        List<String> moves = new ArrayList<>();
        GameField field = game.getGameField();
        // ...

        for (int y = 0; y < FIELD_SIZE; y++) {
            for (int x = 0; x < FIELD_SIZE; x++) {
                addMoveIfValid(field, moves, x, y, x + 1, y);
                addMoveIfValid(field, moves, x, y, x, y + 1);
            }
        }

        return moves;
    }

    private void addMoveIfValid(GameField field, List<String> moves, int fromX, int fromY, int toX, int toY) {
        if (!isInsideField(toX, toY)) {
            return;
        }

        FieldCoordinate from = new FieldCoordinate(fromX, fromY);
        FieldCoordinate to = new FieldCoordinate(toX, toY);

        swap(field, from, to);
        boolean isMatchCreated = new Combinations().hasMatches(field);
        swap(field, from, to);

        if (isMatchCreated) {
            moves.add(toDisplay(from) + " " + toDisplay(to));
        }
    }

    private static void swap(GameField field, FieldCoordinate first, FieldCoordinate second) {
        GameFieldElement temp = field.getFieldElement(first);
        field.setFieldElement(field.getFieldElement(second), first);
        field.setFieldElement(temp, second);
    }

}
```
Здесь мы оперируем нашим реальным полем (game.getGameField();) и наживую меняем позиции в addMoveIfValid(). Каждая проба хода дважды меняет реальную доску партии (туда и потом обратно). 
Между этими двумя записями show() показал бы уже ненастоящую расстановку фишек. Если, например, hasMatches выбросит исключение, второй swap не выполнится, и поле останется в пробном обмене.
Таким образом надо избежать перестановки фишек на реальной доске. Идея в том, чтобы добавить метод, делающий копию сетки (сетка лежит в elements[x][y])
Стало:
```java
public GameField withSwapped(FieldCoordinate first, FieldCoordinate second) {
    GameFieldElement[][] next = new GameFieldElement[fieldSize][fieldSize];
    for (int x = 0; x < fieldSize; x++) {
        for (int y = 0; y < fieldSize; y++) {
            next[x][y] = getFieldElement(new FieldCoordinate(x, y));
        }
    }
    GameFieldElement atFirst = next[first.getX()][first.getY()];
    next[first.getX()][first.getY()] = next[second.getX()][second.getY()];
    next[second.getX()][second.getY()] = atFirst;
    return new GameField(next);
}

// Тогда проба ходов (определение валидного) будет выглядеть следующим образом:
private void addMoveIfValid(GameField field, List<String> moves,
                            int fromX, int fromY, int toX, int toY) {
    if (!isInsideField(toX, toY)) {
        return;
    }
    FieldCoordinate from = new FieldCoordinate(fromX, fromY);
    FieldCoordinate to = new FieldCoordinate(toX, toY);
    GameField swapped = field.withSwapped(from, to);
    if (new Combinations().hasMatches(swapped)) {
        moves.add(toDisplay(from) + " " + toDisplay(to));
    }
}
```
В таком варианте реальная доска не меняется, в движок ничего ненужного не пишется.

2. Второй пример из дипломного, тут тоже достаточно богатое поле для разных оптимизаций:

При обновлении бренда затирается предыдущее состояние, т.е. меняется сам объект. Правильней все же делать копию объекта и сохранять в базу именно ее.
Было:
```java
public Brand updateBrand(Long id, BrandDto brandDetails) {
        Brand brand = repo.findById(id)
                .orElseThrow(() -> new NotFoundException("Brand not found with id: " + id));

        if (brandDetails.name() != null) {
            brand.setName(brandDetails.name());
        }
        if (brandDetails.type() != null) {
            brand.setType(brandDetails.type());
        }
        if (brandDetails.loadCapacity() != 0) {
            brand.setLoadCapacity(brandDetails.loadCapacity());
        }
        if (brandDetails.tank() != 0) {
            brand.setTank(brandDetails.tank());
        }
        if (brandDetails.numberOfSeats() != 0) {
            brand.setNumberOfSeats(brandDetails.numberOfSeats());
        }
        StatisticEvent statisticEvent = new StatisticEvent("brand", "update", LocalDateTime.now());
        //kafkaTemplateStatistic.send("veholder-stats", statisticEvent);
        return repo.save(brand);
    }
```
Стало:
```java
public Brand updateBrand(Long id, BrandDto updatedBrand) {
    Brand current = repo.findById(id)
            .orElseThrow(() -> new NotFoundException("Brand not found with id: " + id));
    // теперь у нас есть current - "снимок" бренда до изменения. В базу уходит копия.
    Brand updated = new Brand(
            current.getId(),
            updatedBrand.name() != null ? updatedBrand.name() : current.getName(),
            updatedBrand.type() != null ? updatedBrand.type() : current.getType(),
            // ...
    );
    return repo.save(updated);
}
```
Теперь, если потребуется легко можно отправить в статистику/аналитику начальное значение бренда до изменения.

3. Третий пример попытался найти в рабочем проекте.

Здесь в принципе наверное такой же смысл переделки: для следующего шага алгоритма нужно новое состояние объекта, а не правка одного общего объекта.
Список незавершенных респонсов, которые необходимо прокинуть дальше: 
```java
//Здесь в случае разбора ошибок в качестве nonTerminatedResponses будет отдельный массив
  nonTerminatedResponses.add(resp);
} else {
// а вот тут явное присваивание входного объекта нашему списку. Получаем, что локальная переменная и поле сообщения теперь один объект. 
// Любая последующая правка списка правит входной объект.
    nonTerminatedResponses = msg.scenarioResultsList;
}
// тут при разных orderId метод убирает все эти строки и вызывает clear(), чтобы нижний блок "прокидывания дальше" их не подхватил:
    nonTerminatedResponses.clear();

// Решение перекладывать сообщение или отдать его как есть принимается сравнением ссылок:
if (nonTerminatedResponses != msg.scenarioResultsList) {
    repackMsg = new ScenarioBatchExecuteRespMessage(msg.rid, msg.runId, msg.runDetail,
                                                    msg.stepNumber, msg.callbackDescription, msg.tryNum, nonTerminatedResponses,
                                                    msg.orderId, msg.equalOrderValue, msg.equalErrorValue, msg.error);
} else {
    repackMsg = msg;
}
```
На отфильтрованной копии (в случае когда мы сами составляли массив: nonTerminatedResponses.add(resp)) clear() очищает только определенный набор ответов. 
На общей ссылке он удаляет значения в msg.scenarioResultsList. Сообщение msg при этом перестаёт быть записью о результате. 
Ну и та же общая ссылка используется как признак того, что список урезанный (if (nonTerminatedResponses != msg.scenarioResultsList))
Стало:
```java
List<ScenarioExecuteResponseMessage> continuingResp = msg.scenarioResultsList.stream()
        .filter(resp -> resp.error == null)
        .toList();
if (!msg.equalOrderValue && !continuingResp.isEmpty()) {
        continuingResp.forEach(resp -> terminateUnsyncedOrder(runInfo, msg, resp));
        continuingResp = List.of();
}
ScenarioBatchExecuteRespMessage repackMsg = msg.withResults(continuingResp);
```
Входное сообщение больше не "портится". После завершения из‑за разных orderId можно просто присвоить пустой список, а не чистить коллекцию. 
msg.scenarioResultsList по-прежнему содержит исходные ответы.
Проверка != уходит: набор респонсов "без ошибок" у нас всегда содержимое списка, а не совпадение указателей. 
Теперь у входа и у следующего шага разные списки, и изменение одного не перезаписывает другой.


