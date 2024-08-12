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
- **PetServiceImpl**: Сервис для работы с типами питомцев.
- **PhotoServiceImpl**: Сервис для работы с фотографиями.
- **UserPetServiceImpl**: Сервис для работы с питомцами пользователей.

## Методы

### 1. handleMessage

- **Описание**: Обрабатывает входящее сообщение от Telegram API. Если пользователь впервые использует чат, добавляет его в базу данных и переходит к анализу сообщений. Иначе перенаправляет пользователя к выбору приюта.
- **Параметры**:
  - Update update: Входящее обновление от Telegram API.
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
  - User user: Сущность пользователя.
  - String pos: Текущая позиция пользователя.
  - String prevPos: Предыдущая позиция пользователя.
  - Long entityId: Идентификатор сущности.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 4. getClientMenu

- **Описание**: Получает меню клиента.
- **Параметры**:
  - Long chatId: Идентификатор чата.
  - String pos: Текущая позиция пользователя.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 5. getShltPetMenu

- **Описание**: Получает меню питомцев приюта.
- **Параметры**:
  - User user: Сущность пользователя.
  - String pos: Текущая позиция пользователя.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 6. getShltUserPetMenu

- **Описание**: Получает меню питомцев у клиентов.
- **Параметры**:
  - User user: Сущность пользователя.
  - String pos: Текущая позиция пользователя.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 7. getClientShltMenu

- **Описание**: Получает меню клиента для выбранного приюта.
- **Параметры**:
  - Long chatId: Идентификатор чата.
  - Long shltId: Идентификатор приюта.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 8. saveUserPos

- **Описание**: Сохраняет текущую позицию пользователя.
- **Параметры**:
  - Long chatId: Идентификатор чата.
  - String pos: Текущая позиция пользователя.
  - String prevPos: Предыдущая позиция пользователя.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 9. switchFunc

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
import com.pengrad.telegrambot.model.File;
import com.pengrad.telegrambot.model.Update;
import com.pengrad.telegrambot.model.request.KeyboardButton;
import com.pengrad.telegrambot.model.request.ReplyKeyboardMarkup;
import com.pengrad.telegrambot.request.*;
import com.pengrad.telegrambot.response.GetFileResponse;
import com.pengrad.telegrambot.response.SendResponse;
import com.vdurmont.emoji.EmojiParser;
import lombok.RequiredArgsConstructor;

import org.apache.tomcat.util.http.fileupload.disk.DiskFileItem;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.configuration.TelegramBotConsts;
import pro.sky.petpartnersbot.entity.*;
import pro.sky.petpartnersbot.service.HandleMessageService;
import pro.sky.petpartnersbot.service.utils.KeyboardsForAnswer;

import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.net.URL;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
import java.time.Duration;
import java.time.LocalDateTime;
import java.time.ZoneOffset;
import java.util.List;
import java.util.Objects;
import java.util.regex.Pattern;

import static com.pengrad.telegrambot.model.request.ParseMode.HTML;
import static pro.sky.petpartnersbot.service.utils.MimeTypeByExtention.getMimeType;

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
    private final PetServiceImpl petService;
    private final PetTypeDictServiceImpl petTypeDictSevice;
    private final PhotoServiceImpl photoService;
    private final UserPetServiceImpl userPetService;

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

        if (foundedUser == null&&userPos==null&&!updateText.equals("Приют")&&!updateText.equals("Клиент")){
            switchFunc("/start",foundedUser,update,chatId,userPos);
        }else{
            if (updateText==null){
                updateText="";
            }
            switchFunc(updateText,foundedUser,update,chatId,userPos);
        }
    }

    /**
     * Получает меню свойств приюта для животных.
     *
     * @param user Сущность юзера.
     * @param pos  Текущая позиция пользователя.
     */
    private void getShltPropsMenu(User user, String pos, String prevPos, Long entityId) {
        SendMessage message;
        SendResponse response;
        List<PropertyDict> shltProps;

        Long petId = null;
        try {
            petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
        } catch (Exception e) {
            logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                    "switchFunc->PetDel", pos, e.getMessage());
        }

        if (user.getShlId() == null) {
            shltProps = propertyDictService.findByEntity(entityId);
        } else {
            shltProps = propertyDictService.findFilledByEntityIdAndPetId(entityId, petId);
        }

        if (shltProps.isEmpty() && entityId.equals(TelegramBotConsts.shelt)) {
            message = new SendMessage(user.getChatId(), "Действующих разделов о приюте " +
                    "не найдено свяжитесь с администратором бота").replyMarkup(new ReplyKeyboardMarkup("Обновить").resizeKeyboard(true)
                    .oneTimeKeyboard(false));
        } else {
            String messageText;
            ReplyKeyboardMarkup propsKeyboard = new ReplyKeyboardMarkup("").resizeKeyboard(true)
                    .oneTimeKeyboard(false);

            for (PropertyDict shltProp : shltProps) {
                propsKeyboard.addRow(new KeyboardButton(shltProp.getName()));
            }
            if (entityId.equals(TelegramBotConsts.shelt)) {
                messageText = messageService.findById("addShltInfo").getText();

                propsKeyboard.addRow(new KeyboardButton("Схема проезда"))
                        .addRow(new KeyboardButton("Назад"))
                        .addRow(new KeyboardButton("Удалить учетную запись"));
            } else {
                messageText = messageService.findById("showPetsProps").getText();
                propsKeyboard.addRow(new KeyboardButton("Имя питомца"))
                        .addRow(new KeyboardButton("Возраст питомца"))
                        .addRow(new KeyboardButton("Тип питомца"))
                        .addRow(new KeyboardButton("Фото питомца"));
                if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                    propsKeyboard.addRow(new KeyboardButton("Удалить питомца"));
                }else{
                    propsKeyboard.addRow(new KeyboardButton("Взять питомца"));
                }
                propsKeyboard.addRow(new KeyboardButton("Назад"));
            }
            message = new SendMessage(user.getChatId(), messageText).replyMarkup(propsKeyboard);

            saveUserPos(user.getChatId(), pos, prevPos);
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
        List<User> shltList = userService.findAllUsersByEntityId(TelegramBotConsts.shelt);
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

    private void getShltPetMenu(User user, String pos) {
        SendMessage message;
        SendResponse response;
        List<Pet> shltPetList;
        if (user.getShlId() == null) {
            shltPetList = petService.getAllShltPets(user.getChatId());
        } else {
            shltPetList = petService.getAllShltPets(user.getShlId());
        }

        String messageText = messageService.findById("showShltPets").getText();

        ReplyKeyboardMarkup propsKeyboard = new ReplyKeyboardMarkup("").resizeKeyboard(true)
                .oneTimeKeyboard(false);

        for (Pet shltPet : shltPetList) {
            propsKeyboard.addRow(new KeyboardButton(shltPet.getName()));
        }
        if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
            propsKeyboard.addRow(new KeyboardButton("Добавить питомца"));
        }
        propsKeyboard.addRow(new KeyboardButton("Назад"));
        message = new SendMessage(user.getChatId(), messageText).replyMarkup(propsKeyboard);
        saveUserPos(user.getChatId(), "Все питомцы приюта", pos);

        //Проверка выполнения отправки сообщения
        response = bot.execute(message);
        checkResponse(response);
    }

    private void getShltUserPetMenu(User user,String pos){
        SendMessage message;
        SendResponse response;
        List<Pet> shltPetList;
        String messageText;

        shltPetList = petService.getAllShltPetsWithUser(user.getChatId());
        ReplyKeyboardMarkup propsKeyboard = new ReplyKeyboardMarkup("").resizeKeyboard(true)
                .oneTimeKeyboard(false);
        if (shltPetList!=null) {
            messageText = messageService.findById("showClientPets").getText();

            for (Pet shltPet : shltPetList) {
                propsKeyboard.addRow(new KeyboardButton(shltPet.getName()));
            }
        }else{
            messageText = "Активные заявки на питомцев отсутсвуют";
        }

        propsKeyboard.addRow(new KeyboardButton("Назад"));
        message = new SendMessage(user.getChatId(), messageText).replyMarkup(propsKeyboard);
        saveUserPos(user.getChatId(),"Питомцы у клиентов",pos);

        //Проверка выполнения отправки сообщения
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

            if(userPetService.getUserPet(chatId)!=null){
                propsKeyboard
                        .addRow(new KeyboardButton("Ваш питомец"))
                        .addRow(new KeyboardButton("Отправить отчет о питомце"));
            }else{
                propsKeyboard
                        .addRow(new KeyboardButton("Все питомцы приюта"));
            }
            propsKeyboard
                    .addRow(new KeyboardButton("Схема проезда"))
                    .addRow(new KeyboardButton("Мой номер телефона"))
                    .addRow(new KeyboardButton("Позвать волонтера"));

            if(userPetService.getUserPet(chatId)==null){
                propsKeyboard
                        .addRow(new KeyboardButton("Выбрать другой приют"))
                        .addRow(new KeyboardButton("Удалить учетную запись"));
            }
            propsKeyboard
                    .addRow(new KeyboardButton("Обновить"));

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
        switch (param) {
            case "/start" -> {
                if (Objects.isNull(user)) {
                    String messageText = messageService.findById("welcomeMessage").getText();
                    message = new SendMessage(chatId, messageText).replyMarkup(KeyboardsForAnswer.START_KEYBOARD);
                    response = bot.execute(message);
                    checkResponse(response);
                } else if (user.getEntityId().equals(TelegramBotConsts.user)) {
                    if (user.getShlId() == null) {
                        getClientMenu(chatId, "/start");
                    } else {
                        getClientShltMenu(chatId, user.getShlId());
                    }
                } else if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                    message = new SendMessage(chatId, "Выберите дальнейшее действие")
                            .replyMarkup(KeyboardsForAnswer.PETS_KEYBOARD);
                    response = bot.execute(message);
                    checkResponse(response);
                    saveUserPos(chatId, "/start", "/start");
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
                message = new SendMessage(chatId, "Выберите дальнейшее действие")
                        .replyMarkup(KeyboardsForAnswer.PETS_KEYBOARD);
                response = bot.execute(message);
                checkResponse(response);
            }
            case "Информация о приюте" -> {
                getShltPropsMenu(user, "Информация о приюте", "/start", TelegramBotConsts.shelt);
            }
            case "Добавить питомца" -> {
                Pet newPet = Pet.builder()
                        .chatId(chatId)
                        .entityId(TelegramBotConsts.pet)
                        .build();
                petService.addPet(newPet);
                getShltPropsMenu(user, "(" + newPet.getPetId() + ")", "Все питомцы приюта", TelegramBotConsts.pet);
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
            case "Все питомцы приюта" -> {
                getShltPetMenu(user, "/start");
            }
            case "Питомцы у клиентов" -> {
                getShltUserPetMenu(user,"/start");
            }
            case "Позвать волонтера" -> {
                AnimalShelterProps prop = animalShelterPropsService.getUserProp(TelegramBotConsts.shltVol, user.getShlId());
                String volChatId = "";
                if (prop != null) {
                    volChatId = prop.getPropVal();
                }

                if (volChatId.isEmpty()) {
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
            case "Удалить питомца" -> {
                Long petId = null;
                try {
                    petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                } catch (Exception e) {
                    logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                            "switchFunc->PetDel", pos, e.getMessage());
                }
                Pet pet = petService.findPetByPetId(petId);

                pet.setDateTo(LocalDateTime.now());
                petService.addPet(pet);
                message = new SendMessage(chatId, "Питомец был удален");
                response = bot.execute(message);
                checkResponse(response);
                saveUserPos(chatId, "Все питомцы приюта", "/start");
                switchFunc(prevPos, user, update, chatId, userPos);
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
            case "Имя питомца" -> {
                Long petId = null;
                try {
                    petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                } catch (Exception e) {
                    logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                            "switchFunc->PetName", pos, e.getMessage());
                }
                String petName = petService.findPetByPetId(petId).getName();

                if (petName == null) {
                    petName = "";
                }
                if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                    message = new SendMessage(chatId, "Вы можете ввести новое имя питомца\n" +
                            "Текущий имя: " + petName).replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                    saveUserPos(chatId, "Имя питомца", pos);
                } else {
                    if (!petName.isEmpty()) {
                        message = new SendMessage(chatId, petName);
                    } else {
                        message = new SendMessage(chatId, "Информация отсутсвует");
                    }
                }
                response = bot.execute(message);
                checkResponse(response);
            }
            case "Ваш питомец" ->{
                UserPet userPet = userPetService.getUserPet(chatId);
                Pet pet = petService.findPetByPetId(userPet.getPetId());
                User shlt = userService.findById(user.getShlId());

                message = new SendMessage(chatId, pet.getName()+"("+pet.getPetId()+")"+" приют: "+shlt.getUserName());
                response = bot.execute(message);
                checkResponse(response);
            }
            case "Взять питомца" ->{
                Long petId = null;
                try {
                    petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                }catch(Exception e){
                    logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                            "switchFunc->PetName",pos,e.getMessage());
                }
                String petName = petService.findPetByPetId(petId).getName();

                AnimalShelterProps prop = animalShelterPropsService.getUserProp(TelegramBotConsts.shltVol, user.getShlId());
                String volChatId = "";
                if (prop != null) {
                    volChatId = prop.getPropVal();
                }

                if (volChatId == "") {
                    message = new SendMessage(chatId, "Приют не указал чат для волонтеров");
                } else {
                    if (petName == null){
                        petName="";
                    }
                    bot.execute(new SendMessage(Long.parseLong(animalShelterPropsService.getUserProp(TelegramBotConsts.shltVol, user.getShlId()).getPropVal())
                            , "Пользователь \n<a href=\"tg://user?id=" + chatId + "\">" +
                            update.message().chat().firstName() + "</a>\nподал заявку на питомца "+petName+"("+petId+")").parseMode(HTML));

                    UserPet userPet = UserPet.builder()
                            .chatId(chatId)
                            .petId(petId)
                            .build();
                    userPetService.saveUserPet(userPet);

                    message = new SendMessage(chatId, "Заявка на питомца передана на рассмотрение");
                    saveUserPos(chatId, "/start", "/start");
                    switchFunc("/start",user,update,chatId,userPos);
                }

                response = bot.execute(message);
                checkResponse(response);
            }
            case "Возраст питомца" -> {
                Long petId = null;
                try {
                    petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                } catch (Exception e) {
                    logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                            "switchFunc->PetAge", pos, e.getMessage());
                }
                String petAge = petService.findPetByPetId(petId).getAge();

                if (petAge == null) {
                    petAge = "";
                }
                if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                    message = new SendMessage(chatId, "Вы можете ввести возраст питомца\n" +
                            "Текущий возраст: " + petAge).replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                    saveUserPos(chatId, "Возраст питомца", pos);
                } else {
                    if (!petAge.isEmpty()) {
                        message = new SendMessage(chatId, petAge);
                    } else {
                        message = new SendMessage(chatId, "Информация отсутсвует");
                    }
                }

                response = bot.execute(message);
                checkResponse(response);
            }
            case "Схема проезда" -> {
                Photo photo = photoService.findPhotoByChatId(chatId);

                if (photo == null) {
                    if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                        message = new SendMessage(chatId, "Вы можете добавить схему проезда\n" +
                                "Текущее фото: ").replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                    } else {
                        message = new SendMessage(chatId, "Схема проезда ещё не добавлена");
                    }
                    response = bot.execute(message);
                    checkResponse(response);
                } else {
                    if (Pattern.matches("^.*\\.gif$", photo.getFilePath())) {
                        SendAnimation animation;
                        if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                            animation = new SendAnimation(chatId, photo.getData())
                                    .caption("Вы можете добавить/обновить схему проезда\n")
                                    .replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                        } else {
                            animation = new SendAnimation(chatId, photo.getData());
                        }
                        response = bot.execute(animation);
                        checkResponse(response);
                    } else if (Pattern.matches("^(?i).*\\.(jpg|jpeg|png|gif|bmp|tiff|webp|svg)$", photo.getFilePath())) {
                        SendPhoto photoMessage;
                        if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                            photoMessage = new SendPhoto(chatId, photo.getData())
                                    .caption("Вы можете добавить/обновить схему проезда\n")
                                    .replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                        } else {
                            photoMessage = new SendPhoto(chatId, photo.getData());
                        }
                        response = bot.execute(photoMessage);
                        checkResponse(response);
                    } else {
                        String prefix = photo.getFilePath().substring(photo.getFilePath().lastIndexOf("/") + 1, photo.getFilePath().lastIndexOf("."));
                        String suffix = photo.getFilePath().substring(photo.getFilePath().lastIndexOf("."));
                        SendDocument sendDocument;
                        DiskFileItem fileItem;
                        try (InputStream in = new ByteArrayInputStream(photo.getData())) {
                            Path tempFile = Files.createTempFile(prefix, suffix);
                            Files.copy(in, tempFile, StandardCopyOption.REPLACE_EXISTING);
                            String mimeType = getMimeType(suffix);
                            if (mimeType == null) {
                                mimeType = "application/octet-stream";
                            }
                            fileItem = new DiskFileItem(tempFile.toFile().getName(), mimeType, true, tempFile.toFile().getName(), (int) tempFile.toFile().length(), tempFile.getParent().toFile());
                            fileItem.getOutputStream().write(Files.readAllBytes(tempFile));

                            java.io.File newFile = new java.io.File(tempFile.toAbsolutePath().toString());
                            if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                                sendDocument = new SendDocument(chatId, newFile)
                                        .caption("Вы можете добавить/обновить схему проезда\n")
                                        .replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                            } else {
                                sendDocument = new SendDocument(chatId, newFile);
                            }
                            response = bot.execute(sendDocument);
                            checkResponse(response);
                        } catch (Exception e) {
                            logger.error("Exception occurred: {}, Request Details: chatId = {} err: {}",
                                    "switchFunc->LoadShemaPhoto", chatId, e.getMessage());
                        }
                    }
                }
                if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                    saveUserPos(chatId, "Схема проезда", "Информация о приюте");
                }
            }
            case "Фото питомца" -> {
                Long petId = null;
                try {
                    petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                } catch (Exception e) {
                    logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                            "switchFunc->PetPhoto", pos, e.getMessage());
                }
                Photo photo = photoService.findPhotoByPetId(petId);

                if (photo == null) {
                    if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                        message = new SendMessage(chatId, "Вы можете добавить фото питомца\n" +
                                "Текущее фото: ").replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                    } else {
                        message = new SendMessage(chatId, "Фото питомца ещё не добавлено");
                    }
                    response = bot.execute(message);
                    checkResponse(response);
                } else {
                    if (Pattern.matches("^.*\\.gif$", photo.getFilePath())) {
                        SendAnimation animation;
                        if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                            animation = new SendAnimation(chatId, photo.getData())
                                    .caption("Вы можете добавить/обновить фото питомца\n")
                                    .replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                        } else {
                            animation = new SendAnimation(chatId, photo.getData());
                        }
                        response = bot.execute(animation);
                        checkResponse(response);
                    } else if (Pattern.matches("^(?i).*\\.(jpg|jpeg|png|gif|bmp|tiff|webp|svg)$", photo.getFilePath())) {
                        SendPhoto photoMessage;
                        if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                            photoMessage = new SendPhoto(chatId, photo.getData())
                                    .caption("Вы можете добавить/обновить фото питомца\n")
                                    .replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                        } else {
                            photoMessage = new SendPhoto(chatId, photo.getData());
                        }
                        response = bot.execute(photoMessage);
                        checkResponse(response);
                    } else {
                        String prefix = photo.getFilePath().substring(photo.getFilePath().lastIndexOf("/") + 1, photo.getFilePath().lastIndexOf("."));
                        String suffix = photo.getFilePath().substring(photo.getFilePath().lastIndexOf("."));
                        SendDocument sendDocument;
                        DiskFileItem fileItem;
                        try (InputStream in = new ByteArrayInputStream(photo.getData())) {
                            Path tempFile = Files.createTempFile(prefix, suffix);
                            Files.copy(in, tempFile, StandardCopyOption.REPLACE_EXISTING);
                            String mimeType = getMimeType(suffix);
                            if (mimeType == null) {
                                mimeType = "application/octet-stream";
                            }
                            fileItem = new DiskFileItem(tempFile.toFile().getName(), mimeType, true, tempFile.toFile().getName(), (int) tempFile.toFile().length(), tempFile.getParent().toFile());
                            fileItem.getOutputStream().write(Files.readAllBytes(tempFile));

                            java.io.File newFile = new java.io.File(tempFile.toAbsolutePath().toString());
                            if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                                sendDocument = new SendDocument(chatId, newFile)
                                        .caption("Вы можете добавить/обновить фото питомца\n")
                                        .replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                            } else {
                                sendDocument = new SendDocument(chatId, newFile);
                            }
                            response = bot.execute(sendDocument);
                            checkResponse(response);
                        } catch (Exception e) {
                            logger.error("Exception occurred: {}, Request Details: petId = {} err: {}",
                                    "switchFunc->LoadPetPhoto", petId, e.getMessage());
                        }
                    }
                }
                if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                    saveUserPos(chatId, "Фото питомца", pos);
                }
            }
            case "Тип питомца" -> {
                Long petId = null;
                try {
                    petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                } catch (Exception e) {
                    logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                            "switchFunc->PetType", pos, e.getMessage());
                }

                Pet pet = petService.findPetByPetId(petId);

                PetTypeDict petTypeDict = petTypeDictSevice.getTypeById(pet.getPetTypeId());

                String typeName = "";

                if (petTypeDict != null) {
                    typeName = petTypeDict.getName();
                }

                List<PetTypeDict> petTypeDictLst = petTypeDictSevice.getAllActiveTypes();

                if (petTypeDictLst.isEmpty()) {
                    if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                        String messageText = EmojiParser.parseToUnicode(messageService.findById("noPetDictTypes").getText());
                        message = new SendMessage(chatId, messageText).replyMarkup(KeyboardsForAnswer.NO_INFO_KEYBOARD_CLNT);
                        saveUserPos(chatId, "Тип питомца", pos);
                    } else {
                        message = new SendMessage(chatId, "Информация не указана");
                    }
                } else {
                    if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                        ReplyKeyboardMarkup propsKeyboard = new ReplyKeyboardMarkup("").resizeKeyboard(true)
                                .oneTimeKeyboard(false);

                        for (PetTypeDict type : petTypeDictLst) {
                            propsKeyboard.addRow(new KeyboardButton(type.getName()));
                        }
                        propsKeyboard.addRow(new KeyboardButton("Назад"));
                        message = new SendMessage(chatId, "Выберите тип питомца\n" +
                                "Текущий тип: " + typeName).replyMarkup(propsKeyboard);
                        saveUserPos(chatId, "Тип питомца", pos);
                    } else {
                        if (!typeName.isEmpty()) {
                            message = new SendMessage(chatId, typeName);
                        } else {
                            message = new SendMessage(chatId, "Информация отсутсвует");
                        }
                    }
                }
                response = bot.execute(message);
                checkResponse(response);
            }
            case "Отчет сделан плохо" ->{
                Long petId = null;
                try {
                    petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                } catch (Exception e) {
                    logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                            "switchFunc->PetType", pos, e.getMessage());
                }
                UserPet userPet = userPetService.getUserPetByPetId(petId);
                message = new SendMessage(userPet.getChatId(),"Дорогой усыновитель, мы заметили, что ты заполняешь отчет " +
                        "не так подробно, как необходимо. Пожалуйста, подойди ответственнее к этому занятию. " +
                        "В противном случае волонтеры приюта будут обязаны самолично проверять " +
                        "условия содержания животного");
                response = bot.execute(message);
                checkResponse(response);
            }
            case "Принять заявку" ->{
                Long petId = null;
                try {
                    petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                } catch (Exception e) {
                    logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                            "switchFunc->PetType", pos, e.getMessage());
                }
                UserPet userPet = userPetService.getUserPetByPetId(petId);
                User clientUser = userService.findById(userPet.getChatId());

                clientUser.setAdoptionDate(LocalDateTime.now().plusDays(1));
                userService.addUser(clientUser);
                message = new SendMessage(chatId,"Питомец теперь считается выданным отчеты будут приниматься с завтрашнего дня");
                response = bot.execute(message);
                checkResponse(response);
                switchFunc(prevPos, user, update, chatId, userPos);
            }
            case "Отклонить/возврат питомца" ->{
                Long petId = null;
                try {
                    petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                } catch (Exception e) {
                    logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                            "switchFunc->PetType", pos, e.getMessage());
                }
                UserPet userPet = userPetService.getUserPetByPetId(petId);
                User clientUser = userService.findById(userPet.getChatId());

                clientUser.setAdoptionDate(null);
                userService.addUser(clientUser);
                userPetService.deleteUserPet(userPet);

                message = new SendMessage(chatId,"Клиенту с текущего момента отказано в питомце или он(питомец) возвращен в питомник");
                response = bot.execute(message);
                checkResponse(response);
                switchFunc(prevPos, user, update, chatId, userPos);
            }
            case "Отправить отчет о питомце" -> {
                LocalDateTime adoptonDay = user.getAdoptionDate();
                Duration duration = Duration.between(adoptonDay.toInstant(ZoneOffset.UTC),LocalDateTime.now().toInstant(ZoneOffset.UTC));

                message = new SendMessage(chatId,"Сегодня "+duration.toDays()+" день отчета заполните пожалуйста отчет по форме:" +
                        " Фото животного, рацион животного, общее самочувствие и привыкание к новому месту," +
                        " Изменения в поведении: отказ от старых привычек, приобретение новых").replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);

                response = bot.execute(message);
                checkResponse(response);
                saveUserPos(chatId,"Отправить отчет о питомце","/start");
            }
            case "Назад", "Обновить" -> {
                switchFunc(prevPos, user, update, chatId, userPos);
            }
            default -> {
                User selectedShlt;
                AnimalShelterProps animalShelterProps;
                PropertyDict shltProp = propertyDictService.findByNameAndEntity(param, TelegramBotConsts.shelt);
                PropertyDict petShltProp = propertyDictService.findByNameAndEntity(param, TelegramBotConsts.pet);
                selectedShlt = userService.findByUserName(param);
                Long petId = null;
                Pet pet;
                PetTypeDict petTypeDict = petTypeDictSevice.getTypeByName(param);
                try {
                    petId = Long.parseLong(param.substring(param.indexOf("(") + 1, param.indexOf(")")));
                } catch (RuntimeException e) {
                    logger.error("Exception occurred: {}, Request Details: param = {} chatId = {} err: {}",
                            "switchFunc->Default", param, chatId, e.getMessage());
                }
                pet = petService.findPetByPetId(petId);
                if (pos.equals("Питомцы у клиентов")){

                    ReplyKeyboardMarkup propsKeyboard = new ReplyKeyboardMarkup("").resizeKeyboard(true)
                            .oneTimeKeyboard(false);

                    UserPet userPet = userPetService.getUserPetByPetId(petId);

                    User clientUser = userService.findById(userPet.getChatId());

                    if(clientUser.getAdoptionDate()==null){
                        propsKeyboard.addRow(new KeyboardButton("Принять заявку"));
                    }
                    propsKeyboard.addRow(new KeyboardButton("Отклонить/возврат питомца"))
                            .addRow("Отчет сделан плохо")
                            .addRow("Назад");

                    message = new SendMessage(chatId,"Выберите дальнейшее действие").replyMarkup(propsKeyboard);
                    response = bot.execute(message);
                    checkResponse(response);
                    saveUserPos(chatId,param,pos);
                } else if (pos.equals("Отправить отчет о питомце")) {
                    var mesPhoto = update.message().photo();
                    var mesFile = update.message().document();

                    String fileId = "";
                    if (mesPhoto != null) {
                        fileId = mesPhoto[mesPhoto.length - 1].fileId();
                    } else if (mesFile != null) {
                        fileId = mesFile.fileId();
                    }

                    GetFile getFileRequest = new GetFile(fileId);
                    GetFileResponse getFileResponse = bot.execute(getFileRequest);
                    File file = getFileResponse.file();

                    if (mesPhoto == null&&mesFile==null) {
                        message = new SendMessage(chatId,"В сообщении отчета отсутствует фото");
                        response = bot.execute(message);
                        checkResponse(response);
                    } else if(update.message().caption()==null){
                        message = new SendMessage(chatId,"В сообщении отчета отсутствует текст");
                        response = bot.execute(message);
                        checkResponse(response);
                    } else {
                        DiskFileItem fileItem;
                        String fileUrl = String.format("https://api.telegram.org/file/bot%s/%s", bot.getToken(), file.filePath());
                        try (InputStream in = new URL(fileUrl).openStream()) {
                            String prefix = file.filePath().substring(file.filePath().lastIndexOf("/") + 1, file.filePath().lastIndexOf("."));
                            String suffix = file.filePath().substring(file.filePath().lastIndexOf(".") + 1);
                            Path tempFile = Files.createTempFile(prefix, suffix);
                            Files.copy(in, tempFile, StandardCopyOption.REPLACE_EXISTING);
                            String mimeType = getMimeType(suffix);
                            if (mimeType == null) {
                                mimeType = "application/octet-stream";
                            }
                            fileItem = new DiskFileItem(tempFile.toFile().getName(), mimeType, true, tempFile.toFile().getName(), (int) tempFile.toFile().length(), tempFile.getParent().toFile());
                            fileItem.getOutputStream().write(Files.readAllBytes(tempFile));
                            java.io.File newFile = new java.io.File(tempFile.toAbsolutePath().toString());

                            if (mesPhoto!=null) {
                                SendPhoto photoMessage = new SendPhoto(Long.parseLong(animalShelterPropsService.getUserProp(TelegramBotConsts.shltVol, user.getShlId()).getPropVal()), newFile)
                                            .caption("Пользователь \n<a href=\"tg://user?id=" + chatId + "\">" +
                                                    update.message().chat().firstName() + "</a>\nприслал отчет:\n"+
                                                    update.message().caption()).parseMode(HTML);
                                response = bot.execute(photoMessage);
                            } else {
                                SendDocument docMessage = new SendDocument(Long.parseLong(animalShelterPropsService.getUserProp(TelegramBotConsts.shltVol, user.getShlId()).getPropVal()), newFile)
                                        .caption("Пользователь \n<a href=\"tg://user?id=" + chatId + "\">" +
                                                update.message().chat().firstName() + "</a>\nприслал отчет:\n"+
                                                update.message().caption()).parseMode(HTML);
                                response = bot.execute(docMessage);
                            }

                            checkResponse(response);
                        }catch(Exception e){
                            logger.error("Exception occurred: {}, Request Details: chatId:{} err: {}",
                                    "uploadPhoto",chatId,e.getMessage());
                        }
                    }
                    switchFunc(prevPos, user, update, chatId, userPos);
                } else if (pos.equals("Все питомцы приюта") || pet != null) {
                    getShltPropsMenu(user, param, "Все питомцы приюта", TelegramBotConsts.pet);
                } else if (pos.equals("Имя питомца")) {
                    if (Pattern.matches("^[a-zA-Zа-яА-ЯёЁ\\- ]+$", update.message().text())) {
                        petId = null;
                        try {
                            petId = Long.parseLong(prevPos.substring(prevPos.indexOf("(") + 1, prevPos.indexOf(")")));
                        } catch (Exception e) {
                            logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                                    "switchFunc->PetNameIns", pos, e.getMessage());
                        }
                        pet = petService.findPetByPetId(petId);
                        pet.setName(update.message().text());
                        petService.addPet(pet);

                        getShltPropsMenu(user, pet.getName() + "(" + petId + ")", "Все питомцы приюта", TelegramBotConsts.pet);
                    } else {
                        message = new SendMessage(chatId, "Имя содержит недопустимые символы").replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                        response = bot.execute(message);
                        checkResponse(response);
                    }
                } else if (pos.equals("Возраст питомца")) {
                    if (Pattern.matches("^[a-zA-Zа-яА-ЯёЁ0-9 ]+$", update.message().text())) {
                        petId = null;
                        try {
                            petId = Long.parseLong(prevPos.substring(prevPos.indexOf("(") + 1, prevPos.indexOf(")")));
                        } catch (Exception e) {
                            logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                                    "switchFunc->PetAgeIns", prevPos, e.getMessage());
                        }
                        pet = petService.findPetByPetId(petId);
                        pet.setAge(update.message().text());
                        petService.addPet(pet);
                        getShltPropsMenu(user, pet.getName() + "(" + petId + ")", "Все питомцы приюта", TelegramBotConsts.pet);
                    } else {
                        message = new SendMessage(chatId, "Возраст содержит недопустимые символы").replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                        response = bot.execute(message);
                        checkResponse(response);
                    }
                } else if (pos.equals("Фото питомца")) {
                    petId = null;
                    try {
                        petId = Long.parseLong(prevPos.substring(prevPos.indexOf("(") + 1, prevPos.indexOf(")")));
                    } catch (Exception e) {
                        logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                                "switchFunc->PetPhotoIns", prevPos, e.getMessage());
                    }
                    pet = petService.findPetByPetId(petId);

                    var mesPhoto = update.message().photo();
                    var mesFile = update.message().document();

                    String fileId = "";
                    if (mesPhoto != null) {
                        fileId = mesPhoto[mesPhoto.length - 1].fileId();
                    } else if (mesFile != null) {
                        fileId = mesFile.fileId();
                    } else {
                        switchFunc(prevPos, user, update, chatId, userPos);
                    }
                    GetFile getFileRequest = new GetFile(fileId);
                    GetFileResponse getFileResponse = bot.execute(getFileRequest);
                    File file = getFileResponse.file();
                    if (file != null) {
                        try {
                            photoService.uploadPhoto(petId, null, file, bot.getToken());
                        } catch (IOException e) {
                            logger.error("Exception occurred: {}, Request Details: petId = {} chatId = {} err: {}",
                                    "uploadPetPhoto", petId, null, e.getMessage());
                        }
                    }
                    getShltPropsMenu(user, pet.getName() + "(" + petId + ")", "Все питомцы приюта", TelegramBotConsts.pet);

                } else if (pos.equals("Схема проезда")) {
                    var mesPhoto = update.message().photo();
                    var mesFile = update.message().document();

                    String fileId = "";
                    if (mesPhoto != null) {
                        fileId = mesPhoto[mesPhoto.length - 1].fileId();
                    } else if (mesFile != null) {
                        fileId = mesFile.fileId();
                    } else {
                        switchFunc(prevPos, user, update, chatId, userPos);
                    }
                    GetFile getFileRequest = new GetFile(fileId);
                    GetFileResponse getFileResponse = bot.execute(getFileRequest);
                    File file = getFileResponse.file();
                    if (file != null) {
                        try {
                            photoService.uploadPhoto(null, chatId, file, bot.getToken());
                        } catch (IOException e) {
                            logger.error("Exception occurred: {}, Request Details: petId = {} chatId = {} err: {}",
                                    "uploadShemaPhoto", null, chatId, e.getMessage());
                        }
                    }
                    switchFunc(prevPos, user, update, chatId, userPos);
                } else if (pos.equals("Проверить номер")) {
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
                } else if (petTypeDict != null) {
                    petId = null;
                    try {
                        petId = Long.parseLong(prevPos.substring(prevPos.indexOf("(") + 1, prevPos.indexOf(")")));
                    } catch (Exception e) {
                        logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                                "switchFunc->PetTypeIns", prevPos, e.getMessage());
                    }
                    pet = petService.findPetByPetId(petId);
                    pet.setPetTypeId(petTypeDict.getPetTypeId());
                    petService.addPet(pet);
                    getShltPropsMenu(user, pet.getName() + "(" + petId + ")", "Все питомцы приюта", TelegramBotConsts.pet);
                } else if (shltProp != null) {
                    if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                        String nowVal = "";
                        try {
                            petId = Long.parseLong(prevPos.substring(prevPos.indexOf("(") + 1, prevPos.indexOf(")")));
                        } catch (Exception e) {
                            logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                                    "switchFunc->PetTypeIns", prevPos, e.getMessage());
                        }
                        if (petId == null) {
                            animalShelterProps = animalShelterPropsService.getUserProp(shltProp.getPropId(), chatId);
                        } else {
                            animalShelterProps = animalShelterPropsService.getPetProp(shltProp.getPropId(), petId);
                        }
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

                } else if (petShltProp != null) {
                    if (user.getEntityId().equals(TelegramBotConsts.shelt)) {
                        String nowVal = "";
                        animalShelterProps = animalShelterPropsService.getUserProp(petShltProp.getPropId(), chatId);
                        if (animalShelterProps != null) {
                            nowVal = animalShelterProps.getPropVal();
                        }
                        message = new SendMessage(chatId, "Введите информацию \"" + petShltProp.getName() + "\".\n" +
                                "Текущая информация: " + nowVal)
                                .replyMarkup(KeyboardsForAnswer.RETURN_KEYBOARD);
                        saveUserPos(chatId, param, pos);
                    } else {
                        String nowVal = "";
                        try {
                            petId = Long.parseLong(pos.substring(pos.indexOf("(") + 1, pos.indexOf(")")));
                        } catch (Exception e) {
                            logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                                    "switchFunc->PetTypeIns", prevPos, e.getMessage());
                        }
                        if (petId == null) {
                            animalShelterProps = animalShelterPropsService.getUserProp(shltProp.getPropId(), chatId);
                        } else {
                            animalShelterProps = animalShelterPropsService.getPetProp(petShltProp.getPropId(), petId);
                        }
                        if (animalShelterProps != null) {
                            nowVal = animalShelterProps.getPropVal();
                        }
                        message = new SendMessage(chatId, nowVal);
                    }

                    response = bot.execute(message);
                    checkResponse(response);

                } else if (selectedShlt != null) {
                    user.setShlId(selectedShlt.getChatId());
                    userService.addUser(user);
                    getClientShltMenu(chatId, user.getShlId());
                } else {
                    shltProp = propertyDictService.findByNameAndEntity(pos, TelegramBotConsts.shelt);
                    petShltProp = propertyDictService.findByNameAndEntity(pos, TelegramBotConsts.pet);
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
                        getShltPropsMenu(user, "Информация о приюте", "/start", TelegramBotConsts.shelt);
                    } else if (petShltProp != null) {
                        petId = null;
                        try {
                            petId = Long.parseLong(prevPos.substring(prevPos.indexOf("(") + 1, prevPos.indexOf(")")));
                        } catch (Exception e) {
                            logger.error("Exception occurred: {}, Request Details: param = {} err: {}",
                                    "switchFunc->petShltProp", prevPos, e.getMessage());
                        }
                        pet = petService.findPetByPetId(petId);
                        animalShelterProps = animalShelterPropsService.getUserProp(petShltProp.getPropId(), chatId);
                        if (animalShelterProps != null) {
                            animalShelterProps.setDateTo(LocalDateTime.now());
                            animalShelterPropsService.addShelterProp(animalShelterProps);
                        }
                        animalShelterProps = AnimalShelterProps.builder()
                                .chatId(chatId)
                                .propId(petShltProp.getPropId())
                                .propVal(update.message().text())
                                .petId(petId)
                                .build();
                        animalShelterPropsService.addShelterProp(animalShelterProps);
                        getShltPropsMenu(user, pet.getName() + "(" + petId + ")", "Все питомцы приюта", TelegramBotConsts.pet);
                    } else {
                        if (user.getEntityId().equals(TelegramBotConsts.user)) {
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

# 4. PetServiceImpl

## Описание
Этот сервисный класс отвечает за работу с сущностями Pet. Он предоставляет методы для получения, добавления и поиска питомцев.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **PetRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа Pet.

## Методы

### 1. getAllShltPets

- **Описание**: Получает всех питомцев для заданного идентификатора чата.
- **Параметры**:
  - Long chatId: Идентификатор чата.
- **Возвращаемое значение**: Возвращает список объектов Pet, соответствующих заданному идентификатору чата.

### 2. getAllShltPetsWithUser

- **Описание**: Получает всех питомцев для заданного идентификатора чата, включая информацию о пользователе.
- **Параметры**:
  - Long chatId: Идентификатор чата.
- **Возвращаемое значение**: Возвращает список объектов Pet, соответствующих заданному идентификатору чата, с дополнительной информацией о пользователе.

### 3. addPet

- **Описание**: Добавляет нового питомца в базу данных.
- **Параметры**:
  - Pet pet: Объект, который нужно добавить.
- **Возвращаемое значение**: Возвращает добавленный объект Pet.

### 4. findPetByPetId

- **Описание**: Находит питомца по заданному идентификатору питомца.
- **Параметры**:
  - Long petId: Идентификатор питомца.
- **Возвращаемое значение**: Возвращает объект Pet, соответствующий заданному идентификатору питомца.

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.Pet;
import pro.sky.petpartnersbot.repository.PetRepository;
import pro.sky.petpartnersbot.service.PetService;

import java.util.List;

/**
 * Сервис для работы с сущностями Pet.
 */
@Service
@RequiredArgsConstructor
public class PetServiceImpl implements PetService {
    private final Logger logger = LoggerFactory.getLogger(PetServiceImpl.class);
    private final PetRepository repository;

    public List<Pet> getAllShltPets(Long chatId){
        logger.info("Was invoked getAllShltPets method");
        return repository.getAllByChatId(chatId);
    }

    public List<Pet> getAllShltPetsWithUser(Long chatId){
        return repository.getAllByChatIdWithUser(chatId);
    }

    public Pet addPet(Pet pet){
        repository.save(pet);
        return pet;
    }
    public Pet findPetByPetId(Long petId){
        logger.info("Was invoked findPetByPetId method");
        return repository.findByPetId(petId);
    }
}
```

# 5. PetTypeDictServiceImpl

## Описание
Этот сервисный класс отвечает за работу с типами питомцев. Он предоставляет методы для получения всех активных типов питомцев, а также для поиска типа питомца по его идентификатору или названию.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **PetTypeDictRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа PetTypeDict.

## Методы

### 1. getAllActiveTypes

- **Описание**: Получает все активные типы питомцев.
- **Параметры**: Нет.
- **Возвращаемое значение**: Возвращает список объектов PetTypeDict, представляющих активные типы питомцев.

### 2. getTypeById

- **Описание**: Находит тип питомца по заданному идентификатору.
- **Параметры**:
  - Long petTypeId: Идентификатор типа питомца.
- **Возвращаемое значение**: Возвращает объект PetTypeDict, соответствующий заданному идентификатору типа питомца.

### 3. getTypeByName

- **Описание**: Находит тип питомца по заданному названию.
- **Параметры**:
  - String name: Название типа питомца.
- **Возвращаемое значение**: Возвращает объект PetTypeDict, соответствующий заданному названию типа питомца.

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.PetTypeDict;
import pro.sky.petpartnersbot.repository.PetTypeDictRepository;
import pro.sky.petpartnersbot.service.PetTypeDictService;

import java.util.List;

/**
 * Сервис для работы с типами питомцев.
 */
@Service
@RequiredArgsConstructor
public class PetTypeDictServiceImpl implements PetTypeDictService {
    private final Logger logger = LoggerFactory.getLogger(PetTypeDictServiceImpl.class);
    private final PetTypeDictRepository repository;

    @Override
    public List<PetTypeDict> getAllActiveTypes(){
        logger.info("Was invoked getAllActiveTypes method");
        return repository.getAllActivePetTypes();
    }

    @Override
    public PetTypeDict getTypeById(Long petTypeId){
        logger.info("Was invoked getTypeById method");
        return repository.findByPetTypeId(petTypeId);
    }

    @Override
    public PetTypeDict getTypeByName(String name){
        logger.info("Was invoked getTypeByName method");
        return repository.getTypeByName(name);
    }
}
```

# 5. PhotoServiceImpl

## Описание
Этот сервисный класс отвечает за работу с фотографиями питомцев и чатов. Он предоставляет методы для поиска фотографий по идентификатору питомца или чата, а также для загрузки новых фотографий.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **PhotoRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа Photo.

## Методы

### 1. findPhotoByPetId

- **Описание**: Находит фотографию по заданному идентификатору питомца.
- **Параметры**: 
  - long petId: Идентификатор питомца.
- **Возвращаемое значение**: Возвращает объект Photo, соответствующий заданному идентификатору питомца.

### 2. findPhotoByChatId

- **Описание**: Находит фотографию по заданному идентификатору чата.
- **Параметры**:
  - long chatId: Идентификатор чата.
- **Возвращаемое значение**: Возвращает объект Photo, соответствующий заданному идентификатору чата.

### 3. uploadPhoto

- **Описание**: Загружает новую фотографию для питомца или чата.
- **Параметры**:
  - Long petId: Идентификатор питомца.
  - Long chatId: Идентификатор чата.
  - File photoFile: Файл фотографии.
  - String token: Токен для доступа к API Telegram.
- **Возвращаемое значение**: Возвращает объект PetTypeDict, соответствующий заданному названию типа питомца.
- **Исключения**: Может выбрасывать исключение IOException.

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import com.pengrad.telegrambot.model.File;
import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import org.apache.tomcat.util.http.fileupload.disk.DiskFileItem;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.Photo;
import pro.sky.petpartnersbot.repository.PhotoRepository;
import pro.sky.petpartnersbot.service.PhotoService;

import java.io.*;
import java.net.URL;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

import static pro.sky.petpartnersbot.service.utils.MimeTypeByExtention.getMimeType;

/**
 * Сервис для работы с фотографиями питомцев и чатов.
 */
@Service
@RequiredArgsConstructor
public class PhotoServiceImpl implements PhotoService {
    private final Logger logger = LoggerFactory.getLogger(PhotoServiceImpl.class);
    private final PhotoRepository repository;

    @Override
    @Transactional
    public Photo findPhotoByPetId (long petId) {
        logger.info("Was invoked findPhotoByPetId method");
        return repository.findByPetId(petId);
    }

    @Override
    @Transactional
    public Photo findPhotoByChatId (long chatId) {
        logger.info("Was invoked findPhotoByChatId method");
        return repository.findByChatId(chatId);
    }

    @Override
    @Transactional
    public void uploadPhoto(Long petId,Long chatId, File photoFile, String token) throws IOException {
        Photo photo;
        logger.info("Was invoked uploadPhoto method");
        DiskFileItem fileItem;
        String fileUrl = String.format("https://api.telegram.org/file/bot%s/%s", token, photoFile.filePath());
        try (InputStream in = new URL(fileUrl).openStream()) {
            String prefix = photoFile.filePath().substring(photoFile.filePath().lastIndexOf("/")+1,photoFile.filePath().lastIndexOf(".")) ;
            String suffix = photoFile.filePath().substring(photoFile.filePath().lastIndexOf(".")+1) ;
            Path tempFile = Files.createTempFile(prefix, suffix);
            Files.copy(in, tempFile, StandardCopyOption.REPLACE_EXISTING);
            String mimeType = getMimeType(suffix);
            if (mimeType == null){
                mimeType = "application/octet-stream";
            }
            fileItem = new DiskFileItem(tempFile.toFile().getName(), mimeType, true, tempFile.toFile().getName(), (int)tempFile.toFile().length(), tempFile.getParent().toFile());
            fileItem.getOutputStream().write(Files.readAllBytes(tempFile));

            if (petId!=null){
                photo = findPhotoByPetId(petId);
                if (photo==null) {
                    photo = Photo.builder()
                            .data(fileItem.get())
                            .fileSize(fileItem.getSize())
                            .mediaType(fileItem.getContentType())
                            .filePath(photoFile.filePath())
                            .petId(petId)
                            .build();
                }else {
                    photo.setData(fileItem.get());
                    photo.setFileSize(fileItem.getSize());
                    photo.setFilePath(photoFile.filePath());
                    photo.setMediaType(fileItem.getContentType());
                }
            }else{
                photo = findPhotoByChatId(chatId);
                if (photo==null) {
                photo = Photo.builder()
                        .data(fileItem.get())
                        .fileSize(fileItem.getSize())
                        .mediaType(fileItem.getContentType())
                        .filePath(photoFile.filePath())
                        .chatId(chatId)
                        .build();
                }else {
                    photo.setData(fileItem.get());
                    photo.setFilePath(photoFile.filePath());
                    photo.setFileSize(fileItem.getSize());
                    photo.setMediaType(fileItem.getContentType());
                }
            }
            repository.save(photo);
        } catch (Exception e) {
            logger.error("Exception occurred: {}, Request Details: petId = {} chatId = {} err: {}",
                    "uploadPhoto",petId,chatId,e.getMessage());
        }
    }
}
```

# 6. PropertyDictServiceImpl

## Описание
Этот сервисный класс отвечает за работу со свойствами словаря. Он предоставляет методы для поиска свойств словаря по различным критериям, таким как идентификатор сущности, имя и идентификатор сущности, заполненные свойства по идентификатору чата и сущности, а также заполненные свойства по идентификатору сущности и питомца.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **PropertyDictRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа PropertyDict.

## Методы

### 1. findByEntity

- **Описание**: Находит свойства словаря по заданному идентификатору сущности.
- **Параметры**: 
  - Long id: Идентификатор сущности.
- **Возвращаемое значение**: Возвращает список объектов PropertyDict, соответствующих заданному идентификатору сущности.

### 2. findByNameAndEntity

- **Описание**: Находит свойство словаря по заданному имени и идентификатору сущности.
- **Параметры**:
  - String name: Имя свойства.
  - Long id: Идентификатор сущности.
- **Возвращаемое значение**: Возвращает объект PropertyDict, соответствующий заданному имени и идентификатору сущности.

### 3. findFilledByChatIdAndEntityId

- **Описание**: Находит заполненные свойства словаря по заданным идентификаторам сущности и чата.
- **Параметры**:
  - Long entityId: Идентификатор сущности.
  - Long chatId: Идентификатор чата.
- **Возвращаемое значение**: Возвращает список объектов PropertyDict, соответствующих заданным идентификаторам сущности и чата.

### 4. findFilledByEntityIdAndPetId

- **Описание**: Находит заполненные свойства словаря по заданным идентификаторам сущности и питомца.
- **Параметры**:
  - Long entityId: Идентификатор сущности.
  - Long petId: Идентификатор питомца.
- **Возвращаемое значение**: Возвращает список объектов PropertyDict, соответствующих заданным идентификаторам сущности и питомца.

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.PropertyDict;
import pro.sky.petpartnersbot.repository.PropertyDictRepository;
import pro.sky.petpartnersbot.service.PropertyDictService;

import java.util.List;

/**
 * Сервис для работы со свойствами словаря.
 * Этот класс отвечает за поиск свойств словаря по различным критериям.
 */
@Service
@RequiredArgsConstructor
public class PropertyDictServiceImpl implements PropertyDictService {
    private final Logger logger = LoggerFactory.getLogger(PropertyDictServiceImpl.class);
    private final PropertyDictRepository repository;

    @Override
    public List<PropertyDict> findByEntity(Long id) {
        logger.info("Was invoked findByEntity method");
        return repository.getByEntityId(id);
    }

    @Override
    public PropertyDict findByNameAndEntity(String name, Long id) {
        logger.info("Was invoked findByNameAndEntity method");
        return repository.getByNameAndEntityId(name, id);
    }

    @Override
    public List<PropertyDict> findFilledByChatIdAndEntityId(Long entityId, Long chatId) {
        logger.info("Was invoked findFilledByChatIdAndEntityId method");
        return repository.getChatIdFilled(entityId, chatId);
    }

    @Override
    public List<PropertyDict> findFilledByEntityIdAndPetId(Long entityId, Long petId) {
        logger.info("Was invoked findFilledByEntityIdAndPetId method");
        return repository.getFilledByEntityIdAndPetId(entityId, petId);
    }
}
```

# 7. UserPetServiceImpl

## Описание
Этот сервисный класс отвечает за работу с сущностями UserPet. Он предоставляет методы для сохранения, удаления, а также для поиска сущностей UserPet по идентификатору чата или питомца.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **UserPetRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа UserPet.

## Методы

### 1. saveUserPet

- **Описание**: Сохраняет сущность UserPet в базу данных.
- **Параметры**: 
  - UserPet userPet: Сущность, которую нужно сохранить.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 2. deleteUserPet

- **Описание**: Удаляет сущность UserPet из базы данных.
- **Параметры**:
  - UserPet userPet: Сущность, которую нужно удалить.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### 3. getUserPet

- **Описание**: Находит сущность UserPet по заданному идентификатору чата.
- **Параметры**:
  - Long chatId: Идентификатор чата.
- **Возвращаемое значение**: Возвращает объект UserPet, соответствующий заданному идентификатору чата.

### 4. getUserPetByPetId

- **Описание**: Находит сущность UserPet по заданному идентификатору питомца.
- **Параметры**:
  - Long petId: Идентификатор питомца.
- **Возвращаемое значение**: Возвращает объект UserPet, соответствующий заданному идентификатору питомца.

## Код
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.UserPet;
import pro.sky.petpartnersbot.repository.UserPetRepository;
import pro.sky.petpartnersbot.service.UserPetService;

/**
 * Сервис для работы с сущностями UserPet.
 */
@Service
@RequiredArgsConstructor
public class UserPetServiceImpl implements UserPetService {
    private final Logger logger = LoggerFactory.getLogger(UserPetService.class);
    private final UserPetRepository repository;

    public void saveUserPet(UserPet userPet){
        logger.info("Was invoked saveUserPet method");
        repository.save(userPet);
    }

    public void deleteUserPet(UserPet userPet){
        logger.info("Was invoked deleteUserPet method");
        repository.delete(userPet);
    }

    public UserPet getUserPet(Long chatId){
        logger.info("Was invoked getUserPet method");
        return repository.findByChatId(chatId);
    }

    public UserPet getUserPetByPetId(Long petId){
        logger.info("Was invoked getUserPetByPetId method");
        return repository.findByPetId(petId);
    }

}
```

# 8. UserPosServiceImpl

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

# 9. UserServiceImpl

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