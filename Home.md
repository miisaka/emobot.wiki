Welcome to the python-flask-conuhacks wiki!

postgresql wiki:
CREATE TABLE emotionList(
emotion VARCHAR (15) PRIMARY KEY
);


CREATE TABLE users(
user_id serial PRIMARY KEY,
username VARCHAR (50) UNIQUE NOT NULL,
password VARCHAR (50) NOT NULL,
contactName VARCHAR (50) NOT NULL,
contactNumber INT NOT NULL,
relationToContact VARCHAR (20) NOT NULL
);


CREATE TABLE userEmotion(
row_id serial PRIMARY KEY,
user_id INT NOT NULL,
emotion VARCHAR (15) NOT NULL,
emotionDate DATE NOT NULL,
CONSTRAINT user_id_fk FOREIGN KEY (user_id) 
          REFERENCES users(user_id) MATCH SIMPLE
          ON UPDATE CASCADE ON DELETE CASCADE,
CONSTRAINT emotion_fk FOREIGN KEY (emotion)
          REFERENCES emotionList(emotion) MATCH SIMPLE
          ON UPDATE CASCADE ON DELETE CASCADE
);


.


postgres on terminal: sudo -u postgres psql emodb

INSERT INTO users (username, password, contactname, contactnumber, relationtocontact) VALUES ('fkuser','fkpw','fkcontact','123455','mamamamama');

INSERT INTO userEmotion (user_id, emotion, emotiondate) VALUES (1, 'sadness','2018-01-27');





.



Sqlite:

CREATE TABLE emotionList(
emotion TEXT PRIMARY KEY
);

CREATE TABLE users(
user_id INTEGER PRIMARY KEY,
username TEXT,
password TEXT,
contactName TEXT,
contactNumber INTEGER,
relationToContact TEXT
);

CREATE TABLE userEmotion(
row_id INTEGER PRIMARY KEY,
user_id INTEGER,
emotion TEXT,
emotionDate TEXT,
FOREIGN KEY (user_id) REFERENCES users(user_id),
FOREIGN KEY (emotion) REFERENCES emotionList(emotion)
);


