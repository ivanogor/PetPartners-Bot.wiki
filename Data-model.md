## Entities Overview
This section provides an overview of the data entities used in the project, which are essential for storing and managing information related to pet adoptions and daily reports.

## Message Entity
The `Message` entity represents messages stored in the database. It maps to the "messages" table and contains information about the text and type of the message.

### Fields
- **id**
  - Unique identifier for the message. This field is automatically generated and serves as the primary key in the table.
- **text**
  - The content of the message. This field stores the text of the message.
- **type**
  - The type of the message. This field stores information about the type of the message, which can be used for various purposes such as filtering or processing messages.

### Example Code
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.*;
import lombok.Data;
import lombok.NoArgsConstructor;

/**
 * Entity representing a message in the database.
 * This class maps to the "messages" table in the database and contains information about the text and type of the message.
 */
@Data
@Entity
@Table(name = "messages")
@NoArgsConstructor
public class Message {
    /**
     * Unique identifier for the message.
     * This field is automatically generated and is the primary key in the table.
     */
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")
    private long id;

    /**
     * The content of the message.
     * This field stores the text of the message.
     */
    @Column(name = "text")
    private String text;

    /**
     * The type of the message.
     * This field stores information about the type of the message, which can be used for various purposes such as filtering or processing messages.
     */
    @Column(name = "type")
    private String type;
}