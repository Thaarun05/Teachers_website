# Complete Testing Guide

## 🚀 Quick Start - Running the Website

### Option 1: Using Python HTTP Server (Recommended)
```bash
cd Webssite/Main
python3 -m http.server 8000
```
Then open: **http://localhost:8000/home.html**

### Option 2: Using Node.js HTTP Server
```bash
cd Webssite/Main
npx http-server -p 8000
```
Then open: **http://localhost:8000/home.html**

### Option 3: Direct File Opening
- Open `Webssite/Main/home.html` directly in your browser
- Note: Some features may not work perfectly with `file://` protocol

---

## 📋 Complete Testing Checklist

### 1. Homepage & Demo Form Testing

**Test Steps:**
1. Open `home.html` in browser
2. Click "Book a Demo Class" button
3. Fill out the demo form:
   - Student Name: Test Student
   - Parent Name: Test Parent
   - Age: 10
   - Class: Grade 5
   - Subject: Math
   - Timing: 5-6pm
   - Dates: Mon, Wed, Fri
   - Phone: 1234567890
4. Click Submit
5. Check browser console (F12) → Application → Local Storage → `demoRequests`
6. Should see the demo request saved

**Expected Results:**
- ✅ Form submits successfully
- ✅ Demo request saved to localStorage
- ✅ Email client opens (or shows alert)

---

### 2. Teacher Portal Testing

#### A. Teacher Login
**Test Steps:**
1. From `home.html`, click "Teacher" button
2. Click "Create Account" (if no account exists)
3. Fill in:
   - Name: Test Teacher
   - Account Name: testteacher
   - Password: test1234
   - Confirm Password: test1234
4. Click "Create Account"
5. Should redirect to login form
6. Login with: testteacher / test1234

**Expected Results:**
- ✅ Account created successfully
- ✅ Can login with credentials
- ✅ Redirects to teacher dashboard

#### B. Teacher Dashboard
**Test Steps:**
1. After login, should see teacher dashboard
2. Check navigation buttons work:
   - Home
   - Dashboard
   - Zoom Links
   - Profile
   - Demo Requests

**Expected Results:**
- ✅ All navigation buttons work
- ✅ Dashboard displays correctly

#### C. Attendance System
**Test Steps:**
1. Click "Go to Attendance" from dashboard
2. Select a student (e.g., "Arya")
3. Click date picker and select today's date
4. Click "Add Date"
5. Set status to "Present"
6. Enter hours: 1.5
7. Enter topic: "Math - Algebra"
8. Click "Save & Download PDF" for that student
9. Open browser console → Application → Local Storage
10. Check `studentAttendance` key

**Expected Results:**
- ✅ Date added successfully
- ✅ Can mark present/absent
- ✅ Hours and topic saved
- ✅ Data saved to localStorage
- ✅ PDF downloads (if jsPDF library loaded)

#### D. Zoom Links
**Test Steps:**
1. Click "View Zoom Links" from dashboard
2. Should see list of all zoom meeting links
3. Click any "Join Zoom Meeting" link
4. Should open Zoom in new tab

**Expected Results:**
- ✅ All zoom links displayed
- ✅ Links are clickable
- ✅ Opens Zoom correctly

#### E. Profile Management
**Test Steps:**
1. Click "Account Settings" from dashboard
2. Fill in profile:
   - Name: Test Teacher
   - Email: test@example.com
   - Subjects: Math, Science
   - Availability: Mon-Fri 5-7pm
   - Bio: Test bio
3. Click "Save Profile"
4. Refresh page - should see saved data

**Expected Results:**
- ✅ Profile saves successfully
- ✅ Data persists after refresh
- ✅ Can update password

#### F. Demo Requests (Admin)
**Test Steps:**
1. Click "Demo Requests" from dashboard
2. Should see login form
3. Login with:
   - Account: shobsacademy
   - Password: 20120209
   - Code: 123456
4. Should see demo requests table

**Expected Results:**
- ✅ Can login as admin
- ✅ See all demo requests submitted
- ✅ Table displays correctly

---

### 3. Student Portal Testing

#### A. Student Login
**Test Steps:**
1. From `home.html`, click "Student" button
2. Should redirect to `student.html`
3. Enter name: "Arya"
4. Leave password empty (guest access)
5. Click "Login"
6. OR create account:
   - Name: TestStudent
   - Password: test1234
   - Click "Login"

**Expected Results:**
- ✅ Can login as guest (no password)
- ✅ Can create account with password
- ✅ Redirects to dashboard

#### B. Student Dashboard
**Test Steps:**
1. After login, should see student dashboard
2. Check cards:
   - My Attendance
   - Zoom Meeting Links
   - Assignments
3. Click each card

**Expected Results:**
- ✅ Dashboard displays correctly
- ✅ All cards are clickable
- ✅ Navigation works

#### C. Student Attendance View
**Test Steps:**
1. First, mark attendance as teacher (see Teacher Testing section)
2. Then as student, click "My Attendance"
3. Should see attendance records
4. Check statistics:
   - Total Classes
   - Attended
   - Absent
   - Attendance %
   - Total Hours

**Expected Results:**
- ✅ Attendance data displayed
- ✅ Statistics calculated correctly
- ✅ Table shows dates, status, hours, topics
- ✅ Sorted by date (newest first)

#### D. Student Zoom Links
**Test Steps:**
1. As student "Arya", click "Zoom Links"
2. Should see zoom meeting link
3. Click "Join Zoom Meeting"
4. Try with different student names:
   - "Diya" → Should find link
   - "Devasish" → Should find link
   - "UnknownStudent" → Should show "not found" message

**Expected Results:**
- ✅ Correct zoom link displayed for student
- ✅ Meeting ID and passcode shown
- ✅ Link opens Zoom
- ✅ Unknown students see helpful message

#### E. Student Assignments
**Test Steps:**
1. First, add test assignment (see below)
2. As student, click "Assignments"
3. Should see assignment
4. Click "Mark as Submitted"
5. Refresh page - should show "Submitted"

**Expected Results:**
- ✅ Assignments displayed
- ✅ Can mark as submitted
- ✅ Status updates correctly
- ✅ Overdue assignments highlighted

**To Add Test Assignment:**
Open browser console (F12) and run:
```javascript
let assignments = JSON.parse(localStorage.getItem('studentAssignments') || '{}');
assignments['Arya'] = [{
    title: 'Math Homework Chapter 5',
    subject: 'Mathematics',
    description: 'Complete exercises 1-10 on page 45',
    dueDate: '2024-12-31',
    status: 'pending'
}];
localStorage.setItem('studentAssignments', JSON.stringify(assignments));
```

---

### 4. Parent Access Testing

**Test Steps:**
1. From `home.html`, click "Parent" button
2. Enter student name: "Arya"
3. Click "Continue"
4. Should redirect to student portal with name pre-filled

**Expected Results:**
- ✅ Can access as parent
- ✅ Student name pre-filled
- ✅ Can view student's data

---

### 5. Integration Testing

#### Test Attendance Flow:
1. **Teacher Side:**
   - Login as teacher
   - Go to Attendance
   - Add date for "Arya"
   - Mark as Present, 2 hours, "Math"
   - Save

2. **Student Side:**
   - Login as "Arya"
   - Go to My Attendance
   - Should see the record added by teacher

**Expected Results:**
- ✅ Data syncs between teacher and student portals
- ✅ Student sees teacher's attendance records

#### Test Zoom Links Flow:
1. Teacher updates zoom links in `zoom_links_data.js`
2. Student portal automatically uses updated links

**Expected Results:**
- ✅ Centralized system works
- ✅ Changes reflect immediately

---

## 🐛 Troubleshooting

### Issue: Attendance not showing for student
**Solution:**
- Make sure teacher saved attendance (clicked "Save & Download PDF")
- Check localStorage: `studentAttendance` key exists
- Verify student name matches exactly (case-sensitive)

### Issue: Zoom link not found
**Solution:**
- Check `zoom_links_data.js` file exists
- Verify student name matches entry in zoom links data
- Try exact name match first

### Issue: Demo requests not saving
**Solution:**
- Check browser console for errors
- Verify localStorage is enabled
- Try in incognito/private mode

### Issue: Student can't login
**Solution:**
- Check localStorage: `students` key
- Try guest access (no password)
- Clear browser cache and try again

---

## ✅ Quick Test Script

Run this in browser console to test all features:

```javascript
// Test 1: Check localStorage keys
console.log('Demo Requests:', localStorage.getItem('demoRequests'));
console.log('Student Attendance:', localStorage.getItem('studentAttendance'));
console.log('Students:', localStorage.getItem('students'));
console.log('Teachers:', localStorage.getItem('teachers'));

// Test 2: Add sample attendance
let attendance = JSON.parse(localStorage.getItem('studentAttendance') || '{}');
attendance['Arya'] = [{
    date: new Date().toISOString().split('T')[0],
    present: 'present',
    hours: '2',
    topic: 'Math - Algebra'
}];
localStorage.setItem('studentAttendance', JSON.stringify(attendance));
console.log('✅ Sample attendance added');

// Test 3: Add sample assignment
let assignments = JSON.parse(localStorage.getItem('studentAssignments') || '{}');
assignments['Arya'] = [{
    title: 'Test Assignment',
    subject: 'Math',
    description: 'This is a test assignment',
    dueDate: '2024-12-31',
    status: 'pending'
}];
localStorage.setItem('studentAssignments', JSON.stringify(assignments));
console.log('✅ Sample assignment added');

console.log('All tests complete! Refresh student portal to see changes.');
```

---

## 📊 Test Results Checklist

- [ ] Homepage loads correctly
- [ ] Demo form saves to localStorage
- [ ] Teacher can create account
- [ ] Teacher can login
- [ ] Teacher dashboard works
- [ ] Attendance system saves data
- [ ] Student can view attendance
- [ ] Zoom links work for students
- [ ] Assignments system works
- [ ] Student authentication works
- [ ] Parent access works
- [ ] All navigation links work
- [ ] Error handling works
- [ ] Data persists after refresh

---

## 🎯 Priority Test Scenarios

### Must Test (Critical):
1. Teacher login → Attendance → Student view
2. Student login → View attendance
3. Zoom links matching
4. Demo form submission

### Should Test (Important):
1. Student authentication
2. Assignments feature
3. Profile management
4. Parent access

### Nice to Test (Optional):
1. Error scenarios
2. Edge cases
3. Performance with large data

---

## 💡 Tips

1. **Use Browser DevTools:**
   - F12 → Console: See errors
   - F12 → Application → Local Storage: Check data
   - F12 → Network: Check file loading

2. **Clear Data for Fresh Test:**
   ```javascript
   localStorage.clear();
   location.reload();
   ```

3. **Test Different Browsers:**
   - Chrome
   - Firefox
   - Safari
   - Edge

4. **Test Responsive Design:**
   - Resize browser window
   - Test on mobile device
   - Check all breakpoints

---

Happy Testing! 🚀

