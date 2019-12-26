## User


string username

string email

string password

string address

long birthdate

long role


## Authorization


long user_id

long session_id       

unsigned long id 


## FeatureType


string feature_name

float price_multiplier

unsigned long id    


## Role


string description

unsigned long id    


## Room

int beds


// top-left coords

int tl_x

int tl_y
		

// bottom-right coords

int br_x

int br_y


## RoomFeature


long room_id

long feature_type_id

long room_number

unsigned long id     


## UserRoom



long arrival

long departure

bool is_checked_in

float price

bool paid

long room_id

long user_id

long timestamp