## Обзор
В этом разделе представлены конфигурационные классы, параметры, и используемые константы. Проект PetPartnersBot представляет собой Telegram Bot, предназначенный для взаимодействия с пользователями, приютами и питомцами.

## TelegramBotConfiguration
Класс `TelegramBotConfiguration` отвечает за настройку и создание экземпляра Telegram Bot. Он использует токен, полученный из свойств приложения, для создания и настройки бота.

### Поля
- **token**
  - Токен Telegram бота, полученный из свойств приложения. Этот токен необходим для взаимодействия с Telegram Bot API.

### Методы
- **telegramBot()**
  - Создает и настраивает экземпляр TelegramBot. Удаляет все команды бота перед возвратом экземпляра.

### Пример кода
```java
package pro.sky.petpartnersbot.configuration;

import com.pengrad.telegrambot.TelegramBot;
import com.pengrad.telegrambot.model.DeleteMyCommands;
import lombok.Data;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * Конфигурационный класс для настройки Telegram бота.
 * Этот класс создает и настраивает экземпляр TelegramBot, используя токен, полученный из свойств приложения.
 */
@Data
@Configuration
public class TelegramBotConfiguration {
    /**
     * Токен Telegram бота, полученный из свойств приложения.
     */
    @Value("${telegram.bot.token}")
    private String token;

    /**
     * Создает и настраивает экземпляр TelegramBot.
     * Удаляет все команды бота перед возвратом экземпляра.
     *
     * @return Настроенный экземпляр TelegramBot.
     */
    @Bean
    public TelegramBot telegramBot() {
        TelegramBot bot = new TelegramBot(token);
        bot.execute(new DeleteMyCommands());
        return bot;
    }
}
```

ывф