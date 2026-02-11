# Backend Development Portfolio Solutions

## 1. Music Label Schema Architecture (Assignment 5)
**Tech Stack:** SQL (MySQL)
**Description:** Schema mapping for User and Product Entity-Relationship Diagrams.

```sql
CREATE TABLE Users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(255) NOT NULL,
    firstName VARCHAR(255),
    lastName VARCHAR(255),
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(50)
);

CREATE TABLE UserPhones (
    phone VARCHAR(20),
    userId INT,
    PRIMARY KEY (phone, userId),
    FOREIGN KEY (userId) REFERENCES Users(id) ON DELETE CASCADE
);

CREATE TABLE Products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    stock INT DEFAULT 0,
    price DECIMAL(10, 2),
    isDeleted BOOLEAN DEFAULT FALSE,
    userId INT,
    FOREIGN KEY (userId) REFERENCES Users(id)
);




//Retail Store Database Management (Assignment 6)



CREATE TABLE Suppliers (
    SupplierID INT PRIMARY KEY AUTO_INCREMENT,
    SupplierName TEXT,
    ContactNumber TEXT
);

CREATE TABLE Products (
    ProductID INT PRIMARY KEY AUTO_INCREMENT,
    ProductName TEXT NOT NULL,
    Price DECIMAL(10,2),
    StockQuantity INT,
    SupplierID INT,
    FOREIGN KEY (SupplierID) REFERENCES Suppliers(SupplierID)
);

CREATE TABLE Sales (
    SaleID INT PRIMARY KEY AUTO_INCREMENT,
    ProductID INT,
    QuantitySold INT,
    SaleDate DATE,
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);

ALTER TABLE Products ADD COLUMN Category VARCHAR(255);

ALTER TABLE Products DROP COLUMN Category;

ALTER TABLE Suppliers MODIFY COLUMN ContactNumber VARCHAR(15);

INSERT INTO Suppliers (SupplierName, ContactNumber) VALUES ('FreshFoods', '01001234567');

INSERT INTO Products (ProductName, Price, StockQuantity, SupplierID) 
VALUES 
('Milk', 15.00, 50, 1),
('Bread', 10.00, 30, 1),
('Eggs', 20.00, 40, 1);

INSERT INTO Sales (ProductID, QuantitySold, SaleDate) VALUES (1, 2, '2025-05-20');

UPDATE Products SET Price = 25.00 WHERE ProductName = 'Bread';

DELETE FROM Products WHERE ProductName = 'Eggs';

SELECT p.ProductName, SUM(s.QuantitySold) AS TotalSold 
FROM Sales s
JOIN Products p ON s.ProductID = p.ProductID
GROUP BY p.ProductName;

SELECT * FROM Products ORDER BY StockQuantity DESC LIMIT 1;

SELECT * FROM Suppliers WHERE SupplierName LIKE 'F%';

SELECT * FROM Products WHERE ProductID NOT IN (SELECT DISTINCT ProductID FROM Sales);

SELECT s.SaleID, p.ProductName, s.SaleDate 
FROM Sales s
JOIN Products p ON s.ProductID = p.ProductID;

CREATE USER 'store_manager'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT, INSERT, UPDATE ON *.* TO 'store_manager'@'localhost';

REVOKE UPDATE ON *.* FROM 'store_manager'@'localhost';

GRANT DELETE ON Sales TO 'store_manager'@'localhost';








//Social Media Platform API (Assignment 7)

const { Sequelize, DataTypes, Op } = require('sequelize');
const sequelize = new Sequelize('database', 'username', 'password', { dialect: 'mysql' });

const User = sequelize.define('User', {
    name: { type: DataTypes.STRING },
    email: { type: DataTypes.STRING, unique: true, validate: { isEmail: true } },
    password: { 
        type: DataTypes.STRING, 
        validate: { 
            checkPasswordLength(value) { 
                if (value.length <= 6) throw new Error("Password too short"); 
            } 
        } 
    },
    role: { type: DataTypes.ENUM('user', 'admin') }
}, {
    hooks: {
        beforeCreate: (user) => {
            if (user.name.length <= 2) throw new Error("Name must be greater than 2 chars");
        }
    }
});

const Post = sequelize.define('Post', {
    title: DataTypes.STRING,
    content: DataTypes.TEXT
}, { paranoid: true });

const Comment = sequelize.define('Comment', {
    content: DataTypes.TEXT
});

User.hasMany(Post);
Post.belongsTo(User);
User.hasMany(Comment);
Comment.belongsTo(User);
Post.hasMany(Comment);
Comment.belongsTo(Post);

app.post('/users/signup', async (req, res) => {
    try {
        const exists = await User.findOne({ where: { email: req.body.email } });
        if (exists) return res.json({ message: "Email already exists." });
        await User.create(req.body);
        res.json({ message: "User added successfully." });
    } catch (e) { res.status(400).json({ error: e.message }); }
});

app.put('/users/:id', async (req, res) => {
    try {
        await User.update(req.body, { where: { id: req.params.id }, validate: false });
        res.json({ message: "User created or updated successfully" });
    } catch (e) { res.json({ message: "Error" }); }
});

app.get('/users/by-email', async (req, res) => {
    const user = await User.findOne({ where: { email: req.query.email } });
    user ? res.json({ user }) : res.json({ message: "no user found" });
});

app.get('/user/:id', async (req, res) => {
    const user = await User.findByPk(req.params.id, { attributes: { exclude: ['role'] } });
    res.json(user);
});

app.post('/posts', async (req, res) => {
    await Post.create(req.body);
    res.json({ message: "Post created successfully." });
});

app.delete('/posts/:postId', async (req, res) => {
    const post = await Post.findByPk(req.params.postId);
    if (!post) return res.json({ message: "Post not found" });
    if (post.UserId !== req.body.userId) return res.json({ message: "You are not authorized" }); 
    await post.destroy();
    res.json({ message: "Post deleted." });
});

app.get('/posts/details', async (req, res) => {
    const posts = await Post.findAll({
        attributes: ['id', 'title'],
        include: [
            { model: User, attributes: ['id', 'name'] },
            { model: Comment, attributes: ['id', 'content'] }
        ]
    });
    res.json(posts);
});

app.get('/posts/comment-count', async (req, res) => {
    const posts = await Post.findAll({
        attributes: [
            'id', 'title',
            [sequelize.fn('COUNT', sequelize.col('Comments.id')), 'commentCount']
        ],
        include: [{ model: Comment, attributes: [] }],
        group: ['Post.id']
    });
    res.json(posts);
});

app.post('/comments', async (req, res) => {
    await Comment.bulkCreate(req.body);
    res.json({ message: "comments created." });
});

app.patch('/comments/:commentId', async (req, res) => {
    const comment = await Comment.findByPk(req.params.commentId);
    if (comment.UserId !== req.body.userId) return res.json({ message: "Not authorized" });
    comment.content = req.body.content;
    await comment.save();
    res.json({ message: "Comment updated." });
});

app.post('/comments/find-or-create', async (req, res) => {
    const [comment, created] = await Comment.findOrCreate({
        where: { PostId: req.body.postId, UserId: req.body.userId, content: req.body.content }
    });
    res.json({ comment, created });
});

app.get('/comments/search', async (req, res) => {
    const result = await Comment.findAndCountAll({
        where: { content: { [Op.like]: `%${req.query.word}%` } }
    });
    res.json(result);
});

app.get('/comments/newest/:postId', async (req, res) => {
    const comments = await Comment.findAll({
        where: { PostId: req.params.postId },
        order: [['createdAt', 'DESC']],
        limit: 3
    });
    res.json(comments);
});

app.get('/comments/details/:id', async (req, res) => {
    const comment = await Comment.findByPk(req.params.id, {
        include: [User, Post]
    });
    res.json(comment);
});








//Library System Data Aggregation (Assignment 8)


db.createCollection("books", {
    validator: {
        $jsonSchema: {
            bsonType: "object",
            required: ["title"],
            properties: {
                title: { bsonType: "string", minLength: 1 }
            }
        }
    }
});

db.authors.insertOne({ name: "Author1", nationality: "British" });

db.createCollection("logs", { capped: true, size: 1048576 });

db.books.createIndex({ title: 1 });

db.books.insertOne({ 
    title: "Book1", 
    author: "Ali", 
    year: 1937, 
    genres: ["Fantasy", "Adventure"] 
});

db.books.insertMany([
    { title: "Future", author: "George Orwell", year: 2020, genres: ["Science Fiction"] },
    { title: "To Kill a Mockingbird", author: "Harper Lee", year: 1960, genres: ["Classic", "Fiction"] },
    { title: "Brave New World", author: "Aldous Huxley", year: 2006, genres: ["Dystopian", "Science Fiction"] }
]);

db.logs.insertOne({ book_id: ObjectId("64b5c2d8a123456ef8914"), action: "borrowed" });

db.books.updateOne({ title: "Future" }, { $set: { year: 2022 } });

db.books.find({ title: "Brave New World" });

db.books.find({ year: { $gte: 1990, $lte: 2010 } });

db.books.find({ genres: "Science Fiction" });

db.books.find().sort({ year: -1 }).skip(2).limit(3);

db.books.find({ year: { $type: "int" } });

db.books.find({ genres: { $nin: ["Horror", "Science Fiction"] } });

db.books.deleteMany({ year: { $lt: 2000 } });

db.books.aggregate([
    { $match: { year: { $gt: 2000 } } },
    { $sort: { year: -1 } }
]);

db.books.aggregate([
    { $match: { year: { $gt: 2000 } } },
    { $project: { title: 1, author: 1, year: 1, _id: 0 } }
]);

db.books.aggregate([
    { $unwind: "$genres" }
]);

db.books.aggregate([
    {
        $lookup: {
            from: "logs",
            localField: "_id",
            foreignField: "book_id",
            as: "book_logs"
        }
    }
]);








//Secure Note-Taking Application (Assignment 9)


const mongoose = require('mongoose');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

const userSchema = new mongoose.Schema({
    name: { type: String, required: true },
    email: { type: String, required: true, unique: true },
    password: { type: String, required: true },
    phone: { type: String, required: true }, 
    age: { type: Number, min: 18, max: 60 }
});
const UserModel = mongoose.model('User', userSchema);

const noteSchema = new mongoose.Schema({
    title: { 
        type: String, 
        required: true,
        validate: {
            validator: function(v) { return v !== v.toUpperCase(); },
            message: "Title cannot be entirely uppercase"
        }
    },
    content: { type: String, required: true },
    userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true }
}, { timestamps: true });
const NoteModel = mongoose.model('Note', noteSchema);

const auth = (req, res, next) => {
    const token = req.headers.authorization;
    if (!token) return res.json({ message: "No token" });
    try {
        const decoded = jwt.verify(token, 'secretKey');
        req.userId = decoded.userId;
        next();
    } catch (e) { res.json({ message: "Invalid token" }); }
};

app.post('/users/signup', async (req, res) => {
    try {
        const exists = await UserModel.findOne({ email: req.body.email });
        if (exists) return res.json({ message: "Email already exists." });
        
        const hashedPassword = await bcrypt.hash(req.body.password, 10);
        await UserModel.create({ ...req.body, password: hashedPassword });
        res.json({ message: "User added successfully." });
    } catch (e) { res.json({ error: e.message }); }
});

app.post('/users/login', async (req, res) => {
    const user = await UserModel.findOne({ email: req.body.email });
    if (!user || !await bcrypt.compare(req.body.password, user.password)) {
        return res.json({ message: "Invalid email or password" });
    }
    const token = jwt.sign({ userId: user._id }, 'secretKey', { expiresIn: '1h' });
    res.json({ message: "Login successful", token });
});

app.patch('/users', auth, async (req, res) => {
    if (req.body.email) {
        const exists = await UserModel.findOne({ email: req.body.email });
        if (exists) return res.json({ message: "Email already exists" });
    }
    await UserModel.findByIdAndUpdate(req.userId, req.body);
    res.json({ message: "User updated" });
});

app.delete('/users', auth, async (req, res) => {
    await UserModel.findByIdAndDelete(req.userId);
    res.json({ message: "User deleted" });
});

app.get('/users', auth, async (req, res) => {
    const user = await UserModel.findById(req.userId);
    res.json(user);
});

app.post('/notes', auth, async (req, res) => {
    await NoteModel.create({ ...req.body, userId: req.userId });
    res.json({ message: "Note created" });
});

app.patch('/notes/:noteId', auth, async (req, res) => {
    const note = await NoteModel.findById(req.params.noteId);
    if (!note) return res.json({ message: "Note not found" });
    if (note.userId.toString() !== req.userId) return res.json({ message: "You are not the owner" });
    
    note.title = req.body.title || note.title;
    note.content = req.body.content || note.content;
    await note.save();
    res.json({ message: "updated", note });
});

app.put('/notes/replace/:noteId', auth, async (req, res) => {
    const note = await NoteModel.findById(req.params.noteId);
    if (!note) return res.json({ message: "Note not found" });
    if (note.userId.toString() !== req.userId) return res.json({ message: "You are not the owner" });
    
    await NoteModel.findOneAndReplace({ _id: req.params.noteId }, { ...req.body, userId: req.userId });
    res.json({ message: "Replaced" });
});

app.patch('/notes/all', auth, async (req, res) => {
    await NoteModel.updateMany({ userId: req.userId }, { title: req.body.title });
    res.json({ message: "All notes updated" });
});

app.delete('/notes/:noteId', auth, async (req, res) => {
    const note = await NoteModel.findById(req.params.noteId);
    if (!note) return res.json({ message: "Note not found" });
    if (note.userId.toString() !== req.userId) return res.json({ message: "You are not the owner" });
    
    await note.deleteOne();
    res.json({ message: "Deleted", note });
});

app.get('/notes/paginate-sort', auth, async (req, res) => {
    const { page = 1, limit = 10 } = req.query;
    const notes = await NoteModel.find({ userId: req.userId })
        .sort({ createdAt: -1 })
        .limit(limit * 1)
        .skip((page - 1) * limit);
    res.json(notes);
});

app.get('/notes/:id', auth, async (req, res) => {
    const note = await NoteModel.findById(req.params.id);
    if (!note) return res.json({ message: "Note not found" });
    if (note.userId.toString() !== req.userId) return res.json({ message: "You are not the owner" });
    res.json(note);
});

app.get('/notes/note-by-content', auth, async (req, res) => {
    const note = await NoteModel.findOne({ userId: req.userId, content: req.query.content });
    res.json(note || { message: "No note found" });
});

app.get('/notes/note-with-user', auth, async (req, res) => {
    const notes = await NoteModel.find({ userId: req.userId })
        .populate('userId', 'email')
        .select('title userId createdAt');
    res.json(notes);
});

app.get('/notes/aggregate', auth, async (req, res) => {
    const notes = await NoteModel.aggregate([
        { $match: { title: req.query.title, userId: new mongoose.Types.ObjectId(req.userId) } },
        {
            $lookup: {
                from: 'users',
                localField: 'userId',
                foreignField: '_id',
                as: 'user'
            }
        },
        { $unwind: "$user" },
        { $project: { title: 1, userId: 1, createdAt: 1, "user.name": 1, "user.email": 1 } }
    ]);
    res.json(notes);
});

app.delete('/notes', auth, async (req, res) => {
    await NoteModel.deleteMany({ userId: req.userId });
    res.json({ message: "Deleted" });
});











