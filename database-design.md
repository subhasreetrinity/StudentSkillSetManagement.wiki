students (Parent Table)
| Column Name      | Data Type  | Description                 |
|------------------|------------|-----------------------------|
| student_id       | INT (PK)   | Unique identifier           |
| name             | TEXT       | Full name of the student    |
| date_of_birth    | DATE       | Student’s birth date        |
| enrollment_date  | DATE       | Date of joining the program |
| gender           | TEXT       | Gender of the student       |


literacy_skills (Child Table)

| Column Name           | Data Type | Description                          |
|------------------------|-----------|--------------------------------------|
| skill_id              | INT (PK)  | Unique literacy record ID            |
| student_id            | INT (FK)  | Linked student ID                    |
| date                  | DATE      | Date of assessment                   |
| letter_recognition    | TEXT      | e.g. Emerging/Developing/Mastered    |
| phonics_awareness     | TEXT      |                                      |
| vocabulary_development| TEXT      |                                      |
| reading_comprehension | TEXT      |                                      |
| writing_skills        | TEXT      |                                      |
| listening_skills      | TEXT      |                                      |
| storytelling          | TEXT      |                                      |
| rhyming_words         | TEXT      |                                      |
| sight_words           | TEXT      |                                      |
| sentence_formation    | TEXT      |                                      |
| narrative_skills      | TEXT      |                                      |
| grammar_usage         | TEXT      |                                      |


fine_motor_skills (Child Table)

| Column Name           | Data Type | Description                             |
|------------------------|-----------|-----------------------------------------|
| skill_id              | INT (PK)  | Unique motor record ID                  |
| student_id            | INT (FK)  | Linked student ID                       |
| date                  | DATE      | Date of assessment                      |
| pencil_grasp          | TEXT      | e.g. Not Started/Practicing/Proficient |
| cutting_skills        | TEXT      |                                         |
| tracing_shapes        | TEXT      |                                         |
| buttoning             | TEXT      |                                         |
| coloring_inside_lines | TEXT      |                                         |
| hand_eye_coordination | TEXT      |                                         |


math_skills (Child Table)

| Column Name             | Data Type | Description                            |
|--------------------------|-----------|----------------------------------------|
| skill_id                | INT (PK)  | Unique math record ID                  |
| student_id              | INT (FK)  | Linked student ID                      |
| date                    | DATE      | Date of assessment                     |
| counting                | TEXT      | e.g. Developing/Proficient             |
| number_recognition      | TEXT      |                                        |
| shapes_identification   | TEXT      |                                        |
| pattern_recognition     | TEXT      |                                        |
| simple_addition         | TEXT      |                                        |
| measurement_concepts    | TEXT      |                                        |