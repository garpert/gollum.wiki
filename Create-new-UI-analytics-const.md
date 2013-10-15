                                                                     
                                                                     
                                                                     
                                             
Create code for ios and Android

[https://docs.google.com/a/rounds.com/file/d/0B32xIoYYB0_jbDVxek9TbEhvOGc/edit?usp=drive_web](https://docs.google.com/a/rounds.com/file/d/0B32xIoYYB0_jbDVxek9TbEhvOGc/edit?usp=drive_web)

dbanalytics

alias dbanalytics='mysql -umaster -pGGfcdjhl -[hmobile-analytics.chw9e5vaf0ot.us-east-1.rds.amazonaws.com](http://hmobile-analytics.chw9e5vaf0ot.us-east-1.rds.amazonaws.com/) analytics'

See data dictionary 

 select * from App_dict;

show tables;

 desc COMPONENTS;

Select * from COMPONENTS;

insert into COMPONENTS(name, isvalid) values ("Invite Friends Screen", 1);

 desc ACTION_TYPES;

Select * from ACTION_TYPES;

insert into ACTION_TYPES (name) values ("SMS App Request Button");

# connecting components and actions 

 desc COMPONENT_ACTIONS;

Select * from COMPONENT_ACTIONS;

insert into COMPONENT_ACTIONS values (61, 75, "Number of Friends Invited");

you can download the installation file for Toad MySQL (windows):

[https://docs.google.com/file/d/0B49fOfgWQOWZRWN5YmNKNDBIRDg/edit?usp=sharing](https://docs.google.com/file/d/0B49fOfgWQOWZRWN5YmNKNDBIRDg/edit?usp=sharing)

and this is how you connect:

File -> new -> connection ->

![image alt text](image_0.png)

then to query tables and adding values as you wish:

File -> New -> Editor

Script for iOS and Android 

Select

c.componentid as componentid

, c.name as componenet_name

, a.actionid as actionid

, a.name as action_name

, action_details_name

from

COMPONENTS as c

join

COMPONENT_ACTIONS as ca

on c.componentid = ca.componentid

join

ACTION_TYPES as a

on

ca.actionid = a.actionid

where 

c.isvalid = true

order by

c.name, a.name

;

# IOS

Select concat('Componenet', replace(name, ' ','') , ' = ', componentid , ',') as entry

from

COMPONENTS

where 

isvalid = true

order by componentid;

Select concat('Action', replace(name, ' ','') , ' = ', actionid , ',') as entry

from

ACTION_TYPES

order by actionid;

Select concat('@"', replace(name, ' ','') , '", @"', componentid , '",') as entry

from

COMPONENTS

where 

isvalid = true

order by componentid;

Select concat('@"', replace(name, ' ','') , '", @"', actionid , '",') as entry

from

ACTION_TYPES

order by actionid;

#Android

Select concat(replace(name, ' ','') , '(', componentid , '), ') as entry

from

COMPONENTS

where 

isvalid = true

order by componentid;

Select concat(replace(name, ' ','') , ' (', actionid , '), ') as entry

from

ACTION_TYPES

order by actionid;

Select

c.componentid as componentid

, c.name as componenet_name

, a.actionid as actionid

, a.name as action_name

, count(distinct userid) as Users

, count(*) as Actions

, count(*)/count(distinct userid) as ActionsPerUser

from

COMPONENTS as c

join

USER_ACTIONS as ua

on c.componentid = ua.componentid

join

ACTION_TYPES as a

on

ua.actionid = a.actionid

group by 

c.componentid

, c.name

, a.actionid

, a.name

order by

c.name, a.name

;

Missing signals:

Select Structure.*

from

(

Select

c.componentid as componentid

, c.name as componenet_name

, a.actionid as actionid

, a.name as action_name

from

COMPONENTS as c

join

COMPONENT_ACTIONS as ca

on c.componentid = ca.componentid

join

ACTION_TYPES as a

on

ca.actionid = a.actionid

where 

c.isvalid = true

order by

c.name, a.name

) as Structure

left join

(

Select

c.componentid as componentid

, c.name as componenet_name

, a.actionid as actionid

, a.name as action_name

, count(distinct userid) as Users

, count(*) as Actions

, count(*)/count(distinct userid) as ActionsPerUser

from

COMPONENTS as c

join

USER_ACTIONS as ua

on c.componentid = ua.componentid

join

ACTION_TYPES as a

on

ua.actionid = a.actionid

group by 

c.componentid

, c.name

, a.actionid

, a.name

order by

c.name, a.name

) Actual

on

Structure.componentid = Actual.componentid

and

Structure.actionid = Actual.actionid

Where Actual.componentid is null

order by

 Structure.componenet_name 

, Structure.action_name 

;

Select

c.componentid as componentid

, c.name as componenet_name

, a.actionid as actionid

, a.name as action_name

, timestamp

from

COMPONENTS as c

join

USER_ACTIONS as ua

on c.componentid = ua.componentid

join

ACTION_TYPES as a

on

ua.actionid = a.actionid

where userid = 

order by

timestamp 

;

Select

date(timestamp) as Day

, c.name as componenet_name

, a.name as action_name

, count(distinct userid) as Users

, count(*) as Actions

, count(*)/count(distinct userid) as ActionsPerUser

from

COMPONENTS as c

join

USER_ACTIONS as ua

on c.componentid = ua.componentid

join

ACTION_TYPES as a

on

ua.actionid = a.actionid

where 

(c.componentid = 9 and a.actionid = 17)# Facebook Invite

or

(c.componentid = 9 and a.actionid = 18)# SMS Invite

or

(a.actionid = 7)# Like

or

(a.actionid = 8)# Comment

group by 

Day

, c.componentid

, c.name

, a.actionid

, a.name

order by

Day desc,c.name,  a.name

;

create view

user_actions_detailed

as

Select

 c.name as componenet_name

, a.name as action_name

, ua.*

from

COMPONENTS as c

join

USER_ACTIONS as ua

on c.componentid = ua.componentid

join

ACTION_TYPES as a

on

ua.actionid = a.actionid

;

=========================================

checking analytics

example 

select * from user_actions_detailed where userid=20541456 order by db_timestamp desc limit 50;
