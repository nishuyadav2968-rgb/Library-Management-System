# 📋 Setup Checklist for Library Management System

## Before You Start
- [ ] Node.js installed (v14 or higher)
- [ ] MongoDB ready (local installation OR MongoDB Atlas account)
- [ ] Terminal/Command prompt open

## Setup Steps

### 1. MongoDB Setup
Choose ONE option:

#### Option A: Local MongoDB
- [ ] Install MongoDB from https://www.mongodb.com/try/download/community
- [ ] Start MongoDB service
- [ ] Your connection string: `mongodb://localhost:27017/library_management`

#### Option B: MongoDB Atlas (Free Cloud)
- [ ] Go to https://www.mongodb.com/cloud/atlas
- [ ] Create free account
- [ ] Create a new cluster (Free tier)
- [ ] Click "Connect" → "Connect your application"
- [ ] Copy connection string
- [ ] Replace `<password>` in connection string with your password
- [ ] Whitelist your IP address (0.0.0.0/0 for testing)

### 2. Configure Environment
- [ ] Open `.env` file in the Library folder
- [ ] Replace `MONGO_URI` with your MongoDB connection string
- [ ] (Optional) Change `JWT_SECRET` to a random secure string
- [ ] (Optional) Change `ADMIN_SIGNUP_CODE` if needed
- [ ] Save the file

### 3. Install & Run
- [ ] Open terminal in Library folder
- [ ] Run: `npm install` (if not already done)
- [ ] Run: `npm start`
- [ ] See "Server running on http://localhost:3000" message
- [ ] See "MongoDB connected successfully" message

### 4. Test the Application

#### Create Admin Account
- [ ] Open browser: http://localhost:3000
- [ ] Click "Sign Up"
- [ ] Select "Admin" role
- [ ] Enter admin code: **ADMIN2024**
- [ ] Fill in your details
- [ ] Click "Sign Up"
- [ ] You should be redirected to admin dashboard

#### Add Some Books (As Admin)
- [ ] Go to "Books" page
- [ ] Click "+ Add New Book"
- [ ] Fill in book details:
  - Title: "The Great Gatsby"
  - Author: "F. Scott Fitzgerald"
  - ISBN: "978-0-7432-7356-5"
  - Category: "Fiction"
  - Total Copies: 3
- [ ] Click "Save Book"
- [ ] Add 2-3 more books

#### Create Student Account
- [ ] Logout from admin
- [ ] Click "Sign Up"
- [ ] Keep "Student" role selected
- [ ] Fill in details (including Student ID)
- [ ] Click "Sign Up"
- [ ] You should be redirected to student dashboard

#### Test Borrowing (As Student)
- [ ] Go to "Browse Books"
- [ ] Click "Borrow" on a book
- [ ] Confirm borrowing
- [ ] Go to "My Books"
- [ ] See borrowed book listed
- [ ] Note the due date (14 days from today)

#### Test Returning (As Student)
- [ ] In "My Books" page
- [ ] Click "Return" button
- [ ] Confirm return
- [ ] See book status change to "Returned"

## ✅ Success Criteria

Your system is working if:
- [ ] Server starts without errors
- [ ] MongoDB connection successful
- [ ] Can create admin and student accounts
- [ ] Can login with both accounts
- [ ] Admin can add/edit/delete books
- [ ] Students can borrow and return books
- [ ] Dashboard shows correct statistics
- [ ] All pages load properly

## 🐛 Common Issues & Solutions

### Issue: "MongoDB connection error"
**Solution:**
- Check if MongoDB is running (for local setup)
- Verify MONGO_URI in .env file is correct
- For Atlas: Whitelist IP address (use 0.0.0.0/0 for testing)

### Issue: "Cannot find module"
**Solution:**
- Make sure you're in the Library folder
- Run `npm install` again
- Check if node_modules folder exists

### Issue: "Port 3000 is already in use"
**Solution:**
- Change PORT in .env file to 3001 or another port
- Or stop the other process using port 3000

### Issue: "Invalid token" or "Cannot login"
**Solution:**
- Clear browser cookies and localStorage
- Try signup again
- Check JWT_SECRET is set in .env

### Issue: Books not showing
**Solution:**
- Make sure you're logged in as admin
- Check MongoDB connection
- Try refreshing the page

## 📞 Need More Help?

1. Read QUICKSTART.md for overview
2. Read SETUP.md for detailed instructions
3. Check server terminal for error messages
4. Verify all environment variables in .env

## 🎉 All Done?

If all checkboxes are ticked, congratulations! 🎊

Your Library Management System is:
- ✅ Fully functional
- ✅ Connected to database
- ✅ Ready for use
- ✅ Can manage books and students
- ✅ Has working borrow/return system

**Enjoy your Library Management System! 📚**

---

## Quick Reference

**Admin Dashboard:** http://localhost:3000/admin/dashboard
**Student Dashboard:** http://localhost:3000/student/dashboard
**Default Admin Code:** ADMIN2024

**Start Server:** `npm start`
**Stop Server:** Press `Ctrl + C` in terminal
