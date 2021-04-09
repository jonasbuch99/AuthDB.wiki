Welcome to the AuthDB wiki!
/*CREATE TABLES*/
create table Users(
 userID int identity(1,1) primary key,
 userName varchar(50),
 email varchar(50) unique,
 password binary(64),
 salt uniqueidentifier,
 desctription varchar(max),
 createdOn datetime default getdate()
)


Create table Systems(
sysID int identity(1,1) primary key,
system varchar(max)
)


Create table AccessLevel(
levelID int identity(1,1) primary key,
name varchar(50)
)

Create table Tokens(
tokenID int identity(1,1) primary key,
userID int FOREIGN KEY REFERENCES Users(userID),
sysID int FOREIGN KEY REFERENCES Systems(sysID),
token varchar(max),
createdOn datetime default getdate(),
expireDate AS DATEADD(hour, 6, createdOn)
)

Create table userRightsXref(
userID int FOREIGN KEY REFERENCES Users(userID),
sysID int FOREIGN KEY REFERENCES Systems(sysID),
levelID int FOREIGN KEY REFERENCES AccessLevel(levelID)
)

/*INSERT STATEMENTS*/
insert into Systems(system) 
values('https://api.multiq.com');

insert into AccessLevel(name)
values('Create')
go 
insert into AccessLevel(name)
values('Read')
go 
insert into AccessLevel(name)
values('Update')
go
insert into AccessLevel(name)
values('Delete')

insert into userRightsXref(userID,sysID,levelID)
values(1,1,1)
go 
insert into userRightsXref(userID,sysID,levelID)
values(1,1,4)

declare @password varchar(50) = 'sydtrafik100';
declare @salt uniqueidentifier = newid();
insert into dbo.Users(userName, email , password, salt)
values (
'Jonas Buch',
'jobu@sydtrafik.dk',
HASHBYTES('sha2_512',@password + CAST(@salt as nvarchar(36))),
@salt
);

/* CREATE PROCDURES*/
create proc dbo.LoginProcedure (
@email varchar(50),
@password varchar(100)
)
as begin 
select userID from dbo.Users where email = @email and password = HASHBYTES('sha2_512',@password + CAST(salt as nvarchar(36)))
end

create proc dbo.CreateToken(
@userID int,
@token varchar(max),
@system int)
as 
IF NOT EXISTS (SELECT userID,sysID FROM Tokens WHERE userID = @userId AND sysID = @system)
   BEGIN
       INSERT INTO Tokens(userID, sysID, token)
       VALUES (@userId, @system, @token)
   END
   ELSE
	BEGIN
        SELECT token FROM Tokens WHERE userID = @userId AND sysID = @system
    END


create proc dbo.ValidateAccess(@token varchar(100),@sysID int)
as begin 
DECLARE @userID INTEGER
set @userID = (select userID from Tokens where token = @token and sysID = @sysID);
select levelID from userRightsXref where userID = @userID and sysID = @sysID
end

/*RUN PROCEDURES*/
exec dbo.ValidateAccess
@token = 'DpQD6puKsEOrMvcOXjW/og==', @sysID = 1

exec dbo.CreateToken
@userID = 1, @system = 1, @token = '43423dsad3daq2'

exec dbo.LoginProcedure
@email = 'jobu@sydtrafik.dk',
@password = 'sydtrafik100'


/*SELECT STATEMENTS*/
select * from Users
select * from Tokens
select * from AccessLevel
select * from Systems
select * from userRightsXref


/*DROP TABELS*/
drop table Users
drop table Systems
drop table AccessLevel
drop table Tokens
drop table userRightsXref

/*DROP PROCEDURE*/
drop proc LoginProcedure
drop proc CreateToken
drop proc ValidateAccess
