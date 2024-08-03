В этом разделе представлены сервисные классы, которые отвечают за различные аспекты обработки данных и взаимодействия с пользователями через Telegram бота.

# 1. AnimalShelterPropsServiceImpl

## Описание
Этот сервисный класс, который отвечает за работу со свойствами приютов для животных. Он предоставляет методы для получения и добавления свойств, связанных с приютами.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **AnimalShelterPropsRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа AnimalShelterProps.

## Методы

### 1. getUserProp

- **Описание**: Получает свойства приюта для животных по заданному идентификатору свойства и идентификатору приюта.
- **Параметры**:
  - Long propId: Идентификатор свойства.
  - Long animalShelterId: Идентификатор приюта.
- **Возвращаемое значение**: Возвращает объект AnimalShelterProps, соответствующий заданным параметрам.

### 2. addShelterProp

- **Описание**: Добавляет новое свойство приюта для животных в базу данных.
- **Параметры**:
  - AnimalShelterProps animalShelterProps: Объект, который нужно добавить.
- **Возвращаемое значение**: Метод не возвращает значение (void).

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.AnimalShelterProps;
import pro.sky.petpartnersbot.repository.AnimalShelterPropsRepository;

/**
 * Сервис для работы со свойствами приютов для животных.
 */
@Service
@RequiredArgsConstructor
public class AnimalShelterPropsServiceImpl {
    private final Logger logger = LoggerFactory.getLogger(UserServiceImpl.class);
    private final AnimalShelterPropsRepository animalShelterPropsRepository;

    /**
     * Получает свойства приюта для животных по идентификатору свойства и идентификатору приюта.
     *
     * @param propId идентификатор свойства
     * @param animalShelterId идентификатор приюта
     * @return объект AnimalShelterProps, соответствующий заданным параметрам
     */
    public AnimalShelterProps getUserProp(Long propId, Long animalShelterId) {
        logger.info("Was invoked getVolunteerChat method");
        return animalShelterPropsRepository.getUserProp(propId, animalShelterId);
    }

    /**
     * Добавляет новое свойство приюта для животных.
     *
     * @param animalShelterProps объект AnimalShelterProps, который нужно добавить
     */
    public void addShelterProp(AnimalShelterProps animalShelterProps) {
        animalShelterPropsRepository.save(animalShelterProps);
    }
}
```

# 2. HandleMessageServiceImpl

## Описание
Этот сервисный класс отвечает за обработку сообщений от Telegram бота. Он анализирует и обрабатывает входящие сообщения, а также взаимодействует с пользователем через Telegram.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **TelegramBot**: Объект Telegram бота для отправки сообщений.
- **UserServiceImpl**: Сервис для работы с пользователями.
- **MessageServiceImpl**: Сервис для работы с сообщениями.
- **PropertyDictServiceImpl**: Сервис для работы со свойствами.
- **AnimalShelterPropsServiceImpl**: Сервис для работы со свойствами приютов для животных.
- **UserPosServiceImpl**: Сервис для работы с позициями пользователей.

## Методы

### 1. handleMessage

- **Описание**: Обрабатывает входящее сообщение от Telegram API. Если пользователь впервые использует чат, добавляет его в базу данных и переходит к анализу сообщений. Иначе перенаправляет пользователя к выбору приюта.
- **Параметры**:
  - Long propId: Идентификатор свойства.
  - Long animalShelterId: Идентификатор приюта.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 2. processText

- **Описание**: Анализирует текст сообщения и выполняет соответствующие действия.
- **Параметры**:
  - String updateText: Текст сообщения.
  - Long chatId: Идентификатор чата.
  - Update update: Входящее обновление от Telegram API.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 3. getShltPropsMenu

- **Описание**: Получает меню свойств приюта для животных.
- **Параметры**:
  - Long chatId: Идентификатор чата.
  - String pos: Текущая позиция пользователя.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 4. getClientMenu

- **Описание**: Получает меню клиента.
- **Параметры**:
  - Long chatId: Идентификатор чата.
  - String pos: Текущая позиция пользователя.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 5. getClientShltMenu

- **Описание**: Получает меню клиента для выбранного приюта.
- **Параметры**:
  - Long chatId: Идентификатор чата.
  - Long shltId: Идентификатор приюта.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 6. saveUserPos

- **Описание**: Сохраняет текущую позицию пользователя.
- **Параметры**:
  - Long chatId: Идентификатор чата.
  - String pos: Текущая позиция пользователя.
  - String prevPos: Предыдущая позиция пользователя.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 7. checkResponse

- **Описание**: Проверяет ответ от Telegram API на корректность.
- **Параметры**:
  - SendResponse response: Ответ от Telegram API.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 8. switchFunc

- **Описание**: Обрабатывает функциональность в зависимости от параметра.
- **Параметры**:
  - String param: Параметр для обработки.
  - User user: Пользователь.
  - Update update: Входящее обновление от Telegram API.
  - Long chatId: Идентификатор чата.
  - UserPos userPos: Текущая позиция пользователя.
- **Возвращаемое значение**: Метод не возвращает значение (void).

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import com.pengrad.telegrambot.TelegramBot;
import com.pengrad.telegrambot.model.Update;
import com.pengrad.telegrambot.model.request.KeyboardButton;
import com.pengrad.telegrambot.model.request.ReplyKeyboardMarkup;
import com.pengrad.telegrambot.request.SendMessage;
import com.pengrad.telegrambot.response.SendResponse;
import com.vdurmont.emoji.EmojiParser;
import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.configuration.TelegramBotConsts;
import pro.sky.petpartnersbot.entity.*;
import pro.sky.petpartnersbot.service.HandleMessageService;
import pro.sky.petpartnersbot.service.utils.KeyboardsForAnswer;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Objects;
import java.util.regex.Pattern;

import static com.pengrad.telegrambot.model.request.ParseMode.HTML;

/**
 * Сервис для обработки сообщений от Telegram бота.
 * Этот класс отвечает за анализ и обработку входящих сообщений, а также за взаимодействие с пользователем через Telegram.
 */
@Service
@RequiredArgsConstructor
public class HandleMessageServiceImpl implements HandleMessageService {
    private final Logger logger = LoggerFactory.getLogger(HandleMessageServiceImpl.class);
    private final TelegramBot bot;
    private final UserServiceImpl userService;
    private final MessageServiceImpl messageService;
    private final PropertyDictServiceImpl propertyDictService;
    private final AnimalShelterPropsServiceImpl animalShelterPropsService;
    private final UserPosServiceImpl userPosService;

    /**
     * Обрабатывает входящее сообщение от Telegram API.
     * Если пользователь впервые использует чат, добавляет его в базу данных и переходит к анализу сообщений.
     * Иначе перенаправляет пользователя к выбору приюта.
     *
     * @param update Входящее обновление от Telegram API.
     */
    @Override
    public void handleMessage(Update update) {
        if (update.message() != null) {
            logger.info("Handling message");
            String updateText = update.message().text();
            Long chatId = update.message().chat().id();
            processText(updateText, chatId, update);
        }
    }

    /**
     * Анализирует текст сообщения и выполняет соответствующие действия.
     *
     * @param updateText Текст сообщения.
     * @param chatId     Идентификатор чата.
     */
    private void processText(String updateText, Long chatId, Update update) {
        logger.info("Was invoked switching message with text method");

        UserPos userPos = userPosService.findByChatId(chatId);
        User foundedUser = userService.findById(chatId);
        switchFunc(updateText, foundedUser, update, chatId, userPos);
    }

    /**
     * Получает меню свойств приюта для животных.
     *
     * @param chatId Идентификатор чата.
     * @param pos    Текущая позиция пользователя.
     */
    private void getShltPropsMenu(Long chatId, String pos) {
        SendMessage message;
        SendResponse response;
        List<PropertyDict> shltProps = propertyDictService.findByEntity(TelegramBotConsts.shelt);
        if (shltProps.isEmpty()) {
            message = new SendMessage(chatId, "Действующих разделов о приюте " +
                    "не найдено свяжитесь с администратором бота").replyMarkup(new ReplyKeyboardMarkup("Обновить").resizeKeyboard(true)
                    .oneTimeKeyboard(false));
        } else {
            String messageText = messageService.findById("addShltInfo").getText();

            ReplyKeyboardMarkup propsKeyboard = new ReplyKeyboardMarkup("").resizeKeyboard(true)
                    .oneTimeKeyboard(false);

            for (PropertyDict shltProp : shltProps) {
                propsKeyboard.addRow(new KeyboardButton(shltProp.getName()));
            }

            propsKeyboard.addRow(new KeyboardButton("Удалить учетную запись"));
            message = new SendMessage(chatId, messageText).replyMarkup(propsKeyboard);
            saveUserPos(chatId, "Приют", pos);
        }

        response = bot.execute(message);
        checkResponse(response);
    }

    /**
     * Получает меню клиента.
     *
     * @param chatId Идентификатор чата.
     * @param pos    Текущая позиция пользователя.
     */
    private void getClientMenu(Long chatId, String pos) {
        SendMessage message;
        SendResponse response;
        List<User> shltList = userService.getAllByEntId(TelegramBotConsts.shelt);
        if (shltList.isEmpty()) {
            String messageText = EmojiParser.parseToUnicode(messageService.findById("noAnyShltReg").getText());
            message = new SendMessage(chatId, messageText).replyMarkup(KeyboardsForAnswer.NO_INFO_KEYBOARD);
            saveUserPos(chatId, pos, pos);
        } else {
            String messageText = messageService.findById("getShltList").getText();

            ReplyKeyboardMarkup propsKeyboard = new ReplyKeyboardMarkup("").resizeKeyboard(true)
                    .oneTimeKeyboard(false);

            for (User shlt : shltList) {
                propsKeyboard.addRow(new KeyboardButton(shlt.getUserName()));
            }

            propsKeyboard.addRow(new KeyboardButton("Удалить учетную запись"));
            message = new SendMessage(chatId, messageText).replyMarkup(propsKeyboard);
            saveUserPos(chatId, pos, pos);
        }

        response = bot.execute(message);
        checkResponse(response);
    }

    /**
     * Получает меню клиента для выбранного приюта.
     *
     * @param chatId Идентификатор чата.
     * @param shltId Идентификатор приюта.
     */
    private void getClientShltMenu(Long chatId, Long shltId) {
        SendMessage message;
        SendResponse response;
        List<PropertyDict> shltProps = propertyDictService.findFilledByChatIdAndEntityId(TelegramBotConsts.shelt, shltId);

        if (shltProps.isEmpty()) {
            String messageText = EmojiParser.parseToUnicode(messageService.findById("noAnyShltInfo").getText());
            message = new SendMessage(chatId, messageText).replyMarkup(KeyboardsForAnswer.NO_INFO_KEYBOARD_CLNT);
            saveUserPos(chatId, "/start", "/start");
        } else {
            String messageText = messageService.findById("showShltInfo").getText();

            ReplyKeyboardMarkup propsKeyboard = new ReplyKeyboardMarkup("").resizeKeyboard(true)
                    .oneTimeKeyboard(false);

            for (PropertyDict shltProp : shltProps) {
                propsKeyboard.addRow(new KeyboardButton(shltProp.getName()));
            }

            propsKeyboard
                    .addRow(new KeyboardButton("Мой номер телефона"))
                    .addRow(new KeyboardButton("Позвать волонтера"))
                    .addRow(new KeyboardButton("Выбрать другой приют"))
                    .addRow(new KeyboardButton("Обновить"))
                    .addRow(new KeyboardButton("Удалить учетную запись"));
            message = new SendMessage(chatId, messageText).replyMarkup(propsKeyboard);
            saveUserPos(chatId, "/start", "/start");
        }

        response = bot.execute(message);
        checkResponse(response);
    }

    /**
     * Сохраняет текущую позицию пользователя.
     *
     * @param chatId  Идентификатор чата.
     * @param pos     Текущая позиция пользователя.
     * @param prevPos Предыдущая позиция пользователя.
     */
    private void saveUserPos(Long chatId, String pos, String prevPos) {
        UserPos userPos = UserPos.builder()
                .chatId(chatId)
                .pos(pos)
                .prevPos(prevPos)
                .build();
        userPosService.saveUserPos(userPos);
    }

    /**
     * Проверяет ответ от Telegram API на корректность.
     *
     * @param response Ответ от Telegram API.
     */
    private void checkResponse(SendResponse response) {
        if (!response.isOk()) {
            logger.error("Response isn't correct. Error code: {}", response.errorCode());
        }
    }

    /**
     * Обрабатывает функциональность в зависимости от параметра.
     *
     * @param param   Параметр для обработки.
     * @param user    Пользователь.
     * @param update  Входящее обновление от Telegram API.
     * @param chatId  Идентификатор чата.
     * @param userPos Текущая позиция пользователя.
     */
    private void switchFunc(String param, User user, Update update, Long chatId, UserPos userPos) {
        SendMessage message;
        SendResponse response;
        String pos = "";
        if (userPos != null) {
            pos = userPos.getPos();
        }
        String prevPos = "";
        if (userPos != null) {
            prevPos = userPos.getPrevPos();
        }
        boolean chekAnyShltExist = userService.checkIfAnyExistByEnt(TelegramBotConsts.shelt) != 0;
        switch (param) {
            case "/start" -> {
                if (Objects.isNull(user)) {
                    String messageText = messageService.findById("welcomeMessage").getText();
                    message = new SendMessage(chatId, messageText).replyMarkup(KeyboardsForAnswer.START_KEYBOARD);
                    response = bot.execute(message);
                    checkResponse(response);
                } else if (user.getEntityId() == TelegramBotConsts.user) {
                    if (user.getShlId() == null) {
                        getClientMenu(chatId, "/start");
                    } else {
                        getClientShltMenu(chatId, user.getShlId());
                    }
                } else if (user.getEntityId() == TelegramBotConsts.shelt) {
                    getShltPropsMenu(chatId, "/start");
                }
            }
            case "Приют" -> {
                if (Objects.isNull(user)) {
                    User newUser = User.builder()
                            .chatId(chatId)
                            .userName((update.message().chat().username()))
                            .entityId(TelegramBotConsts.shelt)
                            .build();
                    userService.addUser(newUser);
                }
                getShltPropsMenu(chatId, "/start");
            }
            case "Клиент" -> {
                User newUser = User.builder()
                        .chatId(chatId)
                        .entityId(TelegramBotConsts.user)
                        .userName((update.message().chat().username()))
                        .build();
                userService.addUser(newUser);
                getClientMenu(chatId, "/start");
            }
            case "Позвать волонтера" -> {
                AnimalShelterProps prop = animalShelterPropsService.getUserProp(TelegramBotConsts.shltVol, user.getShlId());
                String volChatId = "";
                if (prop != null) {
                    volChatId = prop.getPropVal();
                }

                if (volChatId == "") {
                    message = new SendMessage(chatId, "Приют не указал чат для волонтеров");
                } else {
                    bot.execute(new SendMessage(Long.parseLong(animalShelterPropsService.getUserProp(TelegramBotConsts.shltVol, user.getShlId()).getPropVal())
                            , "Пользователь \n<a href=\"tg://user?id=" + chatId + "\">" +
                            update.message().chat().firstName() + "</a>\nпросит связаться с волонтером").parseMode(HTML));

                    message = new SendMessage(chatId, "Запрос отправлен. С вами свяжутся в течении 10-15 минут");
                }

                response = bot.execute(message);
                checkResponse(response);
                saveUserPos(chatId, "/start", "/start");
            }
            case "Удалить учетную запись" -> {
                userService.deleteUser(chatId);
                message = new SendMessage(chatId, "Учетная запись удалена").replyMarkup(KeyboardsForAnswer.START_KEYBOARD);
                response = bot.execute(message);
                checkResponse(response);
            }
            case "Выбрать другой приют" -> {
                user.setShlId(null);
                userService.addUser(user);
                getClientMenu(chatId, "/start");
            }
            case "Мой номер телефона" -> {
                String phone = user.getContacts();
                if (phone == null) {
                    phone = "";
                }
                message = new SendMessage(chatId, "Введите номер телефона в формате +7-9**-***-**-**\n" +
                        "Текущий номер: " + phone).replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                response = bot.execute(message);
                checkResponse(response);
                saveUserPos(chatId, "Проверить номер", "/start");
            }
            case "Назад", "Обновить" -> {
                switchFunc(prevPos, user, update, chatId, userPos);
            }
            case "Добавить животное" -> {
                message = new SendMessage(chatId, "Выберите информацию для добавления.").replyMarkup(KeyboardsForAnswer.PET_TO_ADD_KEYBOARD);
                response = bot.execute(message);
                checkResponse(response);
            }
            default -> {
                PropertyDict shltProp;
                User selectedShlt;
                AnimalShelterProps animalShelterProps;
                shltProp = propertyDictService.findByNameAndEntity(param, TelegramBotConsts.shelt);
                selectedShlt = userService.findByUserName(param);
                if (pos.equals("Проверить номер")) {
                    if (Pattern.matches("\\+7-\\d{3}-\\d{3}-\\d{2}-\\d{2}", update.message().text())) {
                        user.setContacts(update.message().text());
                        userService.addUser(user);
                        switchFunc(prevPos, user, update, chatId, userPos);
                    } else {
                        message = new SendMessage(chatId, "Строка не соответствует формату +7-9**-***-**-**").replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                        response = bot.execute(message);
                        checkResponse(response);
                        saveUserPos(chatId, "Проверить номер", "/start");
                    }
                } else if (shltProp != null) {
                    if (user.getEntityId() == TelegramBotConsts.shelt) {
                        String nowVal = "";
                        animalShelterProps = animalShelterPropsService.getUserProp(shltProp.getPropId(), chatId);
                        if (animalShelterProps != null) {
                            nowVal = animalShelterProps.getPropVal();
                        }
                        message = new SendMessage(chatId, "Введите информацию \"" + shltProp.getName() + "\".\n" +
                                "Текущая информация: " + nowVal)
                                .replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                    } else {
                        String nowVal = "";
                        animalShelterProps = animalShelterPropsService.getUserProp(shltProp.getPropId(), user.getShlId());
                        if (animalShelterProps != null) {
                            nowVal = animalShelterProps.getPropVal();
                        }
                        message = new SendMessage(chatId, nowVal);
                    }

                    response = bot.execute(message);
                    checkResponse(response);
                    saveUserPos(chatId, param, pos);

                } else if (selectedShlt != null) {
                    user.setShlId(selectedShlt.getChatId());
                    userService.addUser(user);
                    getClientShltMenu(chatId, user.getShlId());
                } else {
                    shltProp = propertyDictService.findByNameAndEntity(pos, user.getEntityId());
                    if (shltProp != null) {
                        animalShelterProps = animalShelterPropsService.getUserProp(shltProp.getPropId(), chatId);
                        if (animalShelterProps != null) {
                            animalShelterProps.setDateTo(LocalDateTime.now());
                            animalShelterPropsService.addShelterProp(animalShelterProps);
                        }
                        animalShelterProps = AnimalShelterProps.builder()
                                .chatId(chatId)
                                .propId(shltProp.getPropId())
                                .propVal(update.message().text())
                                .build();
                        animalShelterPropsService.addShelterProp(animalShelterProps);
                        getShltPropsMenu(chatId, "/start");
                    } else {
                        if (user.getEntityId() == TelegramBotConsts.user) {
                            message = new SendMessage(chatId, "Вы можете позвать волонтера").replyMarkup(KeyboardsForAnswer.SUPPORT_KEYBOARD);
                        } else {
                            message = new SendMessage(chatId, "Данная функция не поддерживается");
                        }

                        response = bot.execute(message);
                        checkResponse(response);
                    }
                }
            }
        }
    }
}
```

# 3. MessageServiceImpl

## Описание
Этот сервисный класс отвечает за работу с сообщениями. Он предоставляет метод для поиска сообщений по их типу.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **MessageRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа Message.

## Методы

### 1. findById

- **Описание**: Находит сообщение по его типу.
- **Параметры**:
  - String type: Тип сообщения.
- **Возвращаемое значение**: Возвращает объект Message, соответствующий заданному типу.
- **Исключения**: Выбрасывает RuntimeException, если сообщение с заданным типом не найдено.

### 2. addShelterProp

- **Описание**: Добавляет новое свойство приюта для животных в базу данных.
- **Параметры**:
  - AnimalShelterProps animalShelterProps: Объект, который нужно добавить.
- **Возвращаемое значение**: Метод не возвращает значение (void).

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.Message;
import pro.sky.petpartnersbot.repository.MessageRepository;
import pro.sky.petpartnersbot.service.MessageService;

/**
 * Сервис для работы с сообщениями.
 * Этот класс отвечает за поиск сообщений по их типу.
 */
@Service
@RequiredArgsConstructor
public class MessageServiceImpl implements MessageService {
    private final Logger logger = LoggerFactory.getLogger(MessageServiceImpl.class);
    private final MessageRepository repository;

    /**
     * Находит сообщение по его типу.
     *
     * @param type Тип сообщения.
     * @return Объект Message, соответствующий заданному типу.
     * @throws RuntimeException если сообщение с заданным типом не найдено.
     */
    @Override
    public Message findById(String type) {
        logger.info("Was invoked find Message by Type method");
        return repository.findById(type).orElseThrow();
    }
}
```

# 5. UserPosServiceImpl

## Описание
Этот сервисный класс отвечает за работу со свойствами словаря. Он предоставляет методы для поиска свойств словаря по различным критериям.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **UserPosRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа UserPos.

## Методы

### 1. findByChatId

- **Описание**: Находит позицию пользователя по идентификатору чата.
- **Параметры**:
  - Long chatId: Идентификатор чата.
- **Возвращаемое значение**: Возвращает объект UserPos, соответствующий заданному идентификатору чата.

### 2. saveUserPos

- **Описание**: Сохраняет позицию пользователя.
- **Параметры**:
  - UserPos userPos: Объект UserPos, который нужно сохранить.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 3. findFilledByChatIdAndEntityId

- **Описание**: Находит список заполненных свойств словаря по идентификатору сущности и идентификатору чата.
- **Параметры**:
  - Long entity_id: Идентификатор сущности.
  - Long chat_id: Идентификатор чата.
- **Возвращаемое значение**: Возвращает список объектов PropertyDict, соответствующих заданным идентификаторам сущности и чата.

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.UserPos;
import pro.sky.petpartnersbot.repository.UserPosRepository;
import pro.sky.petpartnersbot.service.UserPosService;

/**
 * Сервис для работы с позициями пользователей.
 * Этот класс отвечает за поиск и сохранение позиций пользователей.
 */
@Service
@RequiredArgsConstructor
public class UserPosServiceImpl implements UserPosService {
    private final Logger logger = LoggerFactory.getLogger(UserServiceImpl.class);
    private final UserPosRepository repository;

    /**
     * Находит позицию пользователя по идентификатору чата.
     *
     * @param chatId Идентификатор чата.
     * @return Объект UserPos, соответствующий заданному идентификатору чата.
     */
    public UserPos findByChatId(Long chatId) {
        return repository.findByChatId(chatId);
    }

    /**
     * Сохраняет позицию пользователя.
     *
     * @param userPos Объект UserPos, который нужно сохранить.
     */
    public void saveUserPos(UserPos userPos) {
        repository.save(userPos);
    }
}
```

# 6. UserServiceImpl

## Описание
Этот сервисный класс отвечает за работу с пользователями. Он предоставляет методы для поиска, создания, удаления и других операций с пользователями.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **UsersRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа User.

## Методы

### 1. findById

- **Описание**: Находит пользователя по идентификатору чата.
- **Параметры**:
  - Long chatId: Идентификатор чата.
- **Возвращаемое значение**: Возвращает объект User, соответствующий заданному идентификатору чата..

### 2. addUser

- **Описание**: Сохраняет позицию пользователя.
- **Параметры**:
  - User user: Объект User, который нужно добавить.
- **Возвращаемое значение**: Возвращает объект User, который был добавлен.

### 3. deleteUser

- **Описание**: Удаляет пользователя по идентификатору.
- **Параметры**:
  - long id: Идентификатор пользователя.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 4. checkIfAnyExistByEnt

- **Описание**: Проверяет, существуют ли пользователи по идентификатору сущности.
- **Параметры**:
  - long id: Идентификатор сущности.
- **Возвращаемое значение**: Возвращает количество пользователей, соответствующих заданному идентификатору сущности.

### 5. getAllByEntId

- **Описание**: Получает список пользователей по идентификатору сущности.- **Параметры**:
  - long entity_id: Идентификатор сущности.
- **Возвращаемое значение**: Возвращает список объектов User, соответствующих заданному идентификатору сущности.

### 6. findByUserName

- **Описание**: Находит пользователя по имени пользователя.
- **Параметры**:
  - String userName: Имя пользователя.
- **Возвращаемое значение**: Возвращает объект User, соответствующий заданному имени пользователя.

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.User;
import pro.sky.petpartnersbot.repository.UsersRepository;
import pro.sky.petpartnersbot.service.UserService;

import java.util.List;
import java.util.Objects;

/**
 * Сервис для работы с пользователями.
 * Этот класс отвечает за поиск, создание, удаление и другие операции с пользователями.
 */
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {
    private final Logger logger = LoggerFactory.getLogger(UserServiceImpl.class);
    private final UsersRepository repository;

    /**
     * Находит пользователя по идентификатору чата.
     *
     * @param chatId Идентификатор чата.
     * @return Объект User, соответствующий заданному идентификатору чата.
     */
    @Override
    public User findById(Long chatId) {
        logger.info("Was invoked find PetParent by ChatId method");
        return repository.findByChatId(chatId);
    }

    /**
     * Добавляет нового пользователя.
     *
     * @param user Объект User, который нужно добавить.
     * @return Объект User, который был добавлен.
     */
    @Override
    public User addUser(User user) {
        logger.info("Was invoked create PetParent method");
        return repository.save(user);
    }

    /**
     * Удаляет пользователя по идентификатору.
     *
     * @param id Идентификатор пользователя.
     */
    @Override
    public void deleteUser(long id) {
        logger.info("Was invoked delete PetParent method");
        User obtainedUser = repository.findById(id).orElse(null);
        repository.deleteById(id);
    }

    /**
     * Проверяет, существуют ли пользователи по идентификатору сущности.
     *
     * @param id Идентификатор сущности.
     * @return Количество пользователей, соответствующих заданному идентификатору сущности.
     */
    public int checkIfAnyExistByEnt(long id) {
        return repository.getCntByEntity(id);
    }

    /**
     * Получает список пользователей по идентификатору сущности.
     *
     * @param entity_id Идентификатор сущности.
     * @return Список объектов User, соответствующих заданному идентификатору сущности.
     */
    public List<User> getAllByEntId(long entity_id) {
        return repository.findByEntityId(entity_id);
    }

    /**
     * Находит пользователя по имени пользователя.
     *
     * @param userName Имя пользователя.
     * @return Объект User, соответствующий заданному имени пользователя.
     */
    public User findByUserName(String userName) {
        logger.info("Was invoked find PetParent by user_name method");
        return repository.findByUserName(userName);
    }
}
```