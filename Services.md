# Services

## Обзор
В этом разделе представлены сервисные классы, которые отвечают за различные аспекты обработки данных и взаимодействия с пользователями через Telegram бота.

## HandleMessageServiceImpl
Класс `HandleMessageServiceImpl` отвечает за обработку входящих сообщений от Telegram API. Он анализирует сообщения и выполняет соответствующие действия, такие как добавление пользователя в базу данных или перенаправление к выбору приюта.

### Поля
- **logger**
  - Логгер для записи информации о процессе обработки сообщений.
- **bot**
  - Экземпляр TelegramBot, который используется для отправки сообщений.
- **messageService**
  - Сервис для управления сообщениями.
- **parentService**
  - Сервис для управления объектами PetParent.

### Методы
- **handleMessage(Update update)**
  - Обрабатывает входящее сообщение от Telegram API. Если пользователь впервые использует чат, добавляет его в базу данных и переходит к анализу сообщений. Иначе перенаправляет пользователя к выбору приюта.
- **switchText(String updateText, Long chatId)**
  - Анализирует текст сообщения и выполняет соответствующие действия.

### Пример кода
```java
package pro.sky.petpartnersbot.service.impl;

import com.pengrad.telegrambot.TelegramBot;
import com.pengrad.telegrambot.model.Update;
import com.pengrad.telegrambot.model.request.KeyboardButton;
import com.pengrad.telegrambot.model.request.ReplyKeyboardMarkup;
import com.pengrad.telegrambot.request.SendMessage;
import com.pengrad.telegrambot.response.SendResponse;
import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.PetParent;
import pro.sky.petpartnersbot.service.HandleMessageService;

/**
 * Сервис для обработки сообщений от Telegram бота.
 * Этот класс отвечает за анализ и обработку входящих сообщений, а также за взаимодействие с пользователем через Telegram.
 */
@Service
@RequiredArgsConstructor
public class HandleMessageServiceImpl implements HandleMessageService {
    private final Logger logger = LoggerFactory.getLogger(HandleMessageServiceImpl.class);
    private final TelegramBot bot;
    private final MessageServiceImpl messageService;
    private final PetParentServiceImpl parentService;

    /**
     * Обрабатывает входящее сообщение от Telegram API.
     * Если пользователь впервые использует чат, добавляет его в базу данных и переходит к анализу сообщений.
     * Иначе перенаправляет пользователя к выбору приюта.
     *
     * @param update Входящее обновление от Telegram API.
     */
    @Override
    public void handleMessage(Update update) {
        logger.info("Handling message");
        String updateText = update.message().text().toLowerCase();
        Long chatId = update.message().chat().id();
        if (parentService.findByChatId(chatId) == null) {
            parentService.addParent(new PetParent(1, chatId, update.message().chat().username(),
                    update.message().chat().firstName(), update.message().chat().lastName(),
                    "", false, false));
            switchText(updateText, chatId);
        } else {
            SendMessage message = new SendMessage(chatId, "Переход к выбору приюта <функционал в разработке>");
            SendResponse response = bot.execute(message);
            if (!response.isOk()) {
                logger.error("Response isn't correct. Error code: " + response.errorCode());
            }
            parentService.deleteParent(parentService.findByChatId(chatId).getId());
        }
    }

    /**
     * Анализирует текст сообщения и выполняет соответствующие действия.
     *
     * @param updateText Текст сообщения.
     * @param chatId     Идентификатор чата.
     */
    private void switchText(String updateText, Long chatId) {
        logger.info("Was invoked switching message with text method");
        ReplyKeyboardMarkup keyboard = new ReplyKeyboardMarkup(
                new KeyboardButton("Узнать информацию о приюте"),
                new KeyboardButton("Как взять животное из приюта"),
                new KeyboardButton("Прислать отчет о питомце"),
                new KeyboardButton("Позвать волонтера")
        );
        keyboard.resizeKeyboard(true);
        keyboard.oneTimeKeyboard(false);
        keyboard.selective(false);

        switch (updateText) {
            case "/start":
                String messageText = messageService.findByType("welcomeMessage").getText();
                SendMessage message = new SendMessage(chatId, messageText).replyMarkup(keyboard);
                SendResponse response = bot.execute(message);
                if (!response.isOk()) {
                    logger.error("Response isn't correct. Error code: " + response.errorCode());
                }
                break;
        }
    }
}
```

## MessageServiceImpl

### Описание
Класс `MessageServiceImpl` отвечает за управление сообщениями в приложении. Он предоставляет методы для поиска сообщений по их типу, что позволяет легко находить и использовать сообщения в различных частях приложения.

### Поля
- **logger**
  - Логгер для записи информации о процессе поиска сообщений.
- **repository**
  - Репозиторий для доступа к данным сообщений.

### Методы
- **findByType(String type)**
  - Находит сообщение по заданному типу. Этот метод используется для получения сообщений, которые могут быть использованы в различных сценариях, таких как приветственные сообщения или уведомления.

### Пример кода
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
 * Сервис для управления сообщениями.
 * Этот класс предоставляет методы для поиска сообщений по их типу.
 */
@Service
@RequiredArgsConstructor
public class MessageServiceImpl implements MessageService {
    private final Logger logger = LoggerFactory.getLogger(MessageServiceImpl.class);
    private final MessageRepository repository;

    /**
     * Находит сообщение по заданному типу.
     *
     * @param type Тип сообщения, по которому производится поиск.
     * @return Объект Message, соответствующий заданному типу, или null, если такого сообщения нет.
     */
    @Override
    public Message findByType(String type) {
        logger.info("Was invoked find Message by Type method");
        return repository.findByType(type);
    }
}
```

## PetParentServiceImpl

### Описание
Класс `PetParentServiceImpl` отвечает за управление объектами PetParent в приложении. Он предоставляет методы для поиска, создания и удаления записей о родителях питомцев, что позволяет эффективно управлять данными пользователей, связанных с питомцами.

### Поля
- **logger**
  - Логгер для записи информации о процессе управления объектами PetParent.
- **repository**
  - Репозиторий для доступа к данным PetParent.

### Методы
- **findByChatId(Long chatId)**
  - Находит родителя питомца по заданному идентификатору чата. Этот метод используется для получения информации о пользователе по его идентификатору чата в Telegram.
- **addParent(PetParent petParent)**
  - Создает новую запись о родителе питомца. Этот метод используется для добавления нового пользователя в базу данных.
- **deleteParent(long id)**
  - Удаляет запись о родителе питомца по заданному идентификатору. Этот метод используется для удаления пользователя из базы данных.

### Пример кода
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.PetParent;
import pro.sky.petpartnersbot.repository.PetParentRepository;
import pro.sky.petpartnersbot.service.PetParentService;

/**
 * Сервис для управления объектами PetParent.
 * Этот сервис предоставляет методы для поиска, создания и удаления записей о родителях питомцев.
 */
@Service
@RequiredArgsConstructor
public class PetParentServiceImpl implements PetParentService {
    private final Logger logger = LoggerFactory.getLogger(PetParentServiceImpl.class);
    private final PetParentRepository repository;

    /**
     * Находит родителя питомца по заданному идентификатору чата.
     *
     * @param chatId Идентификатор чата, по которому ищется родитель питомца.
     * @return Объект PetParent, соответствующий заданному идентификатору чата, или null, если такой записи нет.
     */
    @Override
    public PetParent findByChatId(Long chatId) {
        logger.info("Was invoked find PetParent by ChatId method");
        return repository.findByChatId(chatId);
    }

    /**
     * Создает новую запись о родителе питомца.
     *
     * @param petParent Объект PetParent, который нужно сохранить.
     */
    @Override
    public void addParent(PetParent petParent){
        logger.info("Was invoked create PetParent method");
        repository.save(petParent);
    }

    /**
     * Удаляет запись о родителе питомца по заданному идентификатору.
     *
     * @param id Идентификатор записи, которую нужно удалить.
     */
    @Override
    public void deleteParent(long id){
        logger.info("Was invoked delete PetParent method");
        repository.deleteById(id);
    }
}