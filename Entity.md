В этом разделе описываются сущности, используемые в проекте PetPartnersBot\. Каждая сущность представляет собой таблицу в базе данных и содержит соответствующие поля и аннотации для работы с JPA \(Java Persistence API\)\.

## 1. AnimalShelterProps

### Описание
Сущность `AnimalShelterProps` представляет свойства приютов для животных\. Этот класс отображается на таблицу `animal_shelters_props` в базе данных\.

### Поля
- **animalSheltersPropsId**
  - Уникальный идентификатор свойства приюта. Является первичным ключом и генерируется автоматически\.

- **propId**
  - Идентификатор свойства.

- **propVal**
  - Значение свойства.

- **chatId**
  - Идентификатор чата, связанного с питомником\.

- **dateFrom**
  - Дата начала действия свойства. По умолчанию устанавливается на текущее время\.

- **dateTo**
  - Дата окончания действия свойства.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

/**
 * Сущность, представляющая свойства приютов для животных. Этот класс отображается на таблицу "animal_shelters_props" в базе данных.
 */
@Entity
@Data
@Table(name = "animal_shelters_props")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class AnimalShelterProps {
    @Id
    @SequenceGenerator(name = "animal_shelters_props_seq", sequenceName = "animal_shelters_props_seq", allocationSize = 1)
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "animal_shelters_props_seq")
    @Column(name = "animal_shelters_props_id")
    private Long animalSheltersPropsId;

    @Column(name = "prop_id")
    private Long propId;

    @Column(name = "prop_val")
    private String propVal;

    @Column(name = "chat_id")
    private Long chatId;

    @Column(name = "date_from")
    @Builder.Default
    private LocalDateTime dateFrom = LocalDateTime.now();

    @Column(name = "date_to")
    private LocalDateTime dateTo;
}
```

## 2. Message

### Описание
Сущность `Message` представляет сообщение в базе данных. Этот класс отображает таблицу `messages` в базе данных и содержит информацию о тексте и типе сообщения.

### Поля
- **type**
  - Тип сообщения. Является первичным ключом.

- **text**
  - Текст сообщения.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

/**
 * Сущность, представляющая сообщение в базе данных.
 * Этот класс отображает таблицу "messages" в базе
данных и содержит информацию о тексте и типе сообщения.
 */
@Data
@Entity
@Table(name = "messages")
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Message {
    @Id
    @Column(name = "type")
    private String type;

    @Column(name = "text")
    private String text;
}
```

## 3. Pet

### Описание
Сущность Pet представляет животное, находящееся в приюте. Этот класс отображается на таблицу pets в базе данных.

### Поля
- **petId**
  - Уникальный идентификатор животного. Является первичным ключом и генерируется автоматически.

- **name**
  - Имя животного.

- **age**
  - Возраст животного.

- **petTypeId**
  - Идентификатор типа животного.

- **chatId**
  - Идентификатор чата, связанного с животным.

- **dateFrom**
  - Дата и время начала пребывания животного в приюте. По умолчанию устанавливается текущая дата и время.

- **dateTo**
  - Дата и время окончания пребывания животного в приюте.

- **text**
  - Дата и время начала пребывания животного в приюте. По умолчанию устанавливается текущая дата и время.

- **entityId**
  - Идентификатор сущности, связанной с животным.
### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Entity
@Data
@Table(name = "pets")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class Pet {
    @Id
    @SequenceGenerator(name = "pets_seq", sequenceName = "pets_seq", allocationSize = 1)
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "pets_seq")
    @Column(name = "pet_id")
    private Long petId;

    @Column(name = "name")
    private String name;

    @Column(name = "age")
    private String age;

    @Column(name = "pet_type_id")
    private Long petTypeId;

    @Column(name = "chat_id")
    private Long chatId;

    @Column(name = "date_from")
    @Builder.Default
    private LocalDateTime dateFrom = LocalDateTime.now();

    @Column(name = "date_to")
    private LocalDateTime dateTo;

    @Column(name = "entity_id")
    private Long entityId;
}
```

## 4. PetTypeDict

### Описание
Сущность PetTypeDict представляет словарь типов животных. Этот класс отображается на таблицу pet_type_dict в базе данных.

### Поля
- **petTypeId**
  - Уникальный идентификатор типа животного. Является первичным ключом.

- **name**
  - Название типа животного.

- **dateFrom**
  - Дата и время, с которого тип животного стал активным.

- **dateTo**
  - Дата и время, когда тип животного стал неактивным.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

/**
 * Сущность, представляющая словарь типов животных. Этот класс отображается на таблицу "pet_type_dict" в базе данных.
 */
@Entity
@Data
@Table(name = "pet_type_dict")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class PetTypeDict {
    /**
     * Уникальный идентификатор типа животного.
     */
    @Id
    @Column(name = "pet_type_id")
    private Long petTypeId;

    /**
     * Название типа животного.
     */
    @Column(name = "name")
    private String name;

    /**
     * Дата и время, с которого тип животного стал активным.
     */
    @Column(name = "date_from")
    private LocalDateTime dateFrom;

    /**
     * Дата и время, когда тип животного стал неактивным.
     */
    @Column(name = "date_to")
    private LocalDateTime dateTo;
}
```

## 5. Photo

### Описание
Сущность Photo представляет фотографию, связанную с животным. Этот класс отображается на таблицу photos в базе данных.

### Поля
- **photoId**
  - Уникальный идентификатор фотографии. Является первичным ключом и генерируется автоматически.

- **data**
  - Байтовые данные фотографии.

- **filePath**
  - Путь к файлу фотографии.

- **fileSize**
  - Размер файла фотографии.

- **mediaType**
  - Тип медиа.

- **petId**
  - Идентификатор животного, с которым связана фотография.

- **chatId**
  - Идентификатор чата, связанного с фотографией.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

/**
 * Сущность, представляющая фотографию, связанную с животным. Этот класс отображается на таблицу "photos" в базе данных.
 */
@Entity
@Data
@Table(name = "photos")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class Photo {
    @Id
    @SequenceGenerator(name = "photo_seq", sequenceName = "photo_seq", allocationSize = 1)
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "photo_seq")
    @Column(name = "photo_id")
    Long photoId;

    @Lob
    @Column(name = "data")
    byte[] data;

    @Column(name = "file_path")
    String filePath;

    @Column(name = "file_size")
    long fileSize;

    @Column(name = "media_type")
    String mediaType;

    @Column(name = "pet_id")
    Long petId;

    @Column(name = "chat_id")
    Long chatId;
}
```

## 6. PropertyDict

### Описание
Сущность PropertyDict представляет словарь свойств в базе данных. Этот класс отображает таблицу property_dict в базе данных и содержит информацию о различных свойствах, включая идентификатор свойства, имя, даты начала и окончания, а также идентификатор сущности.

### Поля
- **propId**
  - Идентификатор свойства. Является первичным ключом.

- **name**
  - Название свойства.

- **dateFrom**
  - Дата начала действия свойства.

- **dateTo**
  - Дата окончания действия свойства.

- **entityId**
  - Идентификатор сущности, к которой относится свойство.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

/**
 * Сущность, представляющая словарь свойств.
 * Эта сущность используется для хранения информации о различных свойствах в базе данных.
 */
@Entity
@Data
@Table(name = "property_dict")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class PropertyDict {

    @Id
    @Column(name = "prop_id")
    private Long propId;

    @Column(name = "name")
    private String name;

    @Column(name = "date_from")
    private LocalDateTime dateFrom;

    @Column(name = "date_to")
    private LocalDateTime dateTo;

    @Column(name = "entity_id")
    private Long entityId;
}
```

## 7. UserPet

### Описание
Сущность UserPet представляет связь между пользователем и животным. Этот класс отображается на таблицу user_pet в базе данных.

### Поля
- **chatId**
  - Уникальный идентификатор чата пользователя. Является первичным ключом.

- **petId**
  - Идентификатор животного, связанного с пользователем.

- **timeStamp**
  - Время создания или последнего обновления записи. По умолчанию устанавливается текущая дата и время.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

/**
 * Сущность, представляющая связь между пользователем и животным. Этот класс отображается на таблицу "user_pet" в базе данных.
 */
@Entity
@Data
@Table(name = "user_pet")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class UserPet {
    @Id
    @Column(name = "chat_id")
    private Long chatId;

    @Column(name = "pet_id")
    private Long petId;

    @Column(name = "time_stamp")
    @Builder.Default
    private LocalDateTime timeStamp = LocalDateTime.now();
}
```

## 8. UserPos

### Описание
Сущность UserPos представляет текущую и предыдущую позиции пользователя в базе данных. Этот класс отображает таблицу user_pos в базе данных и содержит информацию о текущей и предыдущей позициях пользователя, а также его идентификатор чата.

### Поля
- **chatId**
  - Идентификатор чата пользователя. Является первичным ключом.

- **pos**
  - Текущая позиция пользователя.

- **prevPos**
  - Предыдущая позиция пользователя.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Data
@Table(name = "user_pos")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class UserPos {
    @Id
    @Column(name = "chat_id")
    private Long chatId;

    @Column(name = "pos")
    private String pos;

    @Column(name = "prev_pos")
    private String prevPos;
}
```