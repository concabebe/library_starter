# Feature Analysis - Library Management System

## Overview
This document provides a detailed analysis of all features extracted from the PRD, including primary flows, alternative flows, and error/edge cases for each feature.

---

## 2.1 QUẢN LÝ TÀI KHOẢN (Account Management)

### 2.1.1 Đăng Ký (Registration)
**Feature Name:** User Registration  
**Actor:** Everyone (no login required)  
**Primary Flow:**
1. User clicks "Đăng ký" (Register)
2. User enters: Email, Name, Password, Confirm Password
3. System validates input
4. System creates account with status "Chờ xác nhận" (Pending confirmation)
5. System shows success message

**Alternative Flows:**
- User cancels registration → Return to homepage
- User already has account → Redirect to login page

**Error/Edge Cases:**
- Invalid email format → Show error message
- Name is empty or > 50 characters → Show validation error
- Password < 8 or > 16 characters → Show validation error
- Password and Confirm Password don't match → Show validation error
- Email already exists → Show error "Email đã tồn tại"
- Network error during submission → Show error message, allow retry

---

### 2.1.2 Đăng Nhập (Login)
**Feature Name:** User Login  
**Actor:** Everyone (no login required)  
**Primary Flow:**
1. User enters Email & Password
2. System validates credentials
3. System creates JWT session (24h expiry)
4. System redirects to appropriate dashboard (Reader/Librarian/Admin)

**Alternative Flows:**
- User forgot password → Link to password reset (not detailed in PRD)
- User account is pending → Show message "Tài khoản chưa được xác nhận"
- User account is disabled → Show message "Tài khoản đã bị vô hiệu hóa"

**Error/Edge Cases:**
- Invalid email format → Show validation error
- Password < 8 or > 16 characters → Show validation error
- Invalid credentials → Show error "Email hoặc mật khẩu không đúng"
- Account doesn't exist → Show error "Tài khoản không tồn tại"
- JWT token creation fails → Show error, allow retry
- Session expired → Redirect to login page

---

### 2.1.3 Hồ Sơ Cá Nhân (Personal Profile)
**Feature Name:** Personal Profile Management  
**Actor:** Reader (logged in)  
**Primary Flow:**
1. User navigates to profile page
2. System displays: Name, Email, Phone, Address, Join Date, Borrow Count, Total Fines
3. User can update personal information
4. User can change password
5. System validates and saves changes
6. System shows success message

**Alternative Flows:**
- User only updates personal info (not password) → Save only personal info
- User only changes password → Save only password
- User cancels changes → Discard changes, return to view mode

**Error/Edge Cases:**
- Name is empty or > 50 characters → Show validation error
- Invalid phone format → Show validation error
- Address is empty or > 255 characters → Show validation error
- Old password incorrect (when changing password) → Show error
- New password doesn't meet requirements → Show validation error
- Session expired during update → Redirect to login
- Network error → Show error, allow retry

---

## 2.2 QUẢN LÝ SÁCH (Book Management)

### 2.2.1 Quản lý thể loại sách (Book Category Management)
**Feature Name:** Book Category Management  
**Actor:** Librarian (logged in)  
**Primary Flow:**
1. Librarian views category list in table format
2. Librarian can edit categories directly in table
3. Librarian clicks "Thêm thể loại sách" (Add Category)
4. Librarian enters category name
5. System validates and saves
6. System shows success message

**Alternative Flows:**
- Librarian edits existing category → Update in place
- Librarian cancels adding → Return to list view

**Error/Edge Cases:**
- Category name is empty or > 50 characters → Show validation error
- Category name already exists → Show error "Thể loại đã tồn tại"
- Attempting to delete category with books → Show error "Không thể xóa thể loại có sách", require confirmation
- No confirmation on delete → Cancel delete operation
- Network error → Show error, allow retry

---

### 2.2.2 Thêm Sách Mới (Add New Book)
**Feature Name:** Add New Book  
**Actor:** Librarian (logged in)  
**Primary Flow:**
1. Librarian clicks "Thêm Sách Mới" (Add New Book)
2. Librarian enters: Book Name, Author, Publication Year, ISBN, Category, Description, Quantity
3. System validates all fields
4. System saves book with status "Có sẵn" (Available)
5. System shows success message "Thêm sách thành công"

**Alternative Flows:**
- Librarian cancels → Return to book list
- Librarian selects existing category → Use selected category

**Error/Edge Cases:**
- Book name is empty or > 100 characters → Show validation error
- Invalid ISBN format (not ISBN-10 or ISBN-13) → Show validation error
- Quantity <= 0 or not a number → Show validation error
- Publication year < 1900 or > current year → Show validation error
- Category not selected → Show validation error
- Description is empty or > 255 characters → Show validation error
- Author is empty or > 100 characters → Show validation error
- ISBN already exists → Show error "ISBN đã tồn tại"
- Network error → Show error, allow retry

---

### 2.2.3 Xem Danh Sách Sách (View Book List)
**Feature Name:** View Book List  
**Actor:** Everyone (no login required)  
**Primary Flow:**
1. User views book list page
2. System displays: Book Name, Author, Publication Year, Category, Available Quantity, Borrowed Quantity
3. User can search by book name or author
4. User can filter by category
5. User can sort by: Name (A-Z), Publication Year (Newest), Borrow Count (Most Popular)
6. System paginates results (10 books per page)

**Alternative Flows:**
- User searches with no results → Show "Không tìm thấy sách"
- User applies multiple filters → Combine filters
- User clears search/filters → Show all books

**Error/Edge Cases:**
- No books in database → Show empty state message
- Network error loading books → Show error, allow retry
- Invalid pagination page → Redirect to page 1

---

### 2.2.4 Xem Chi Tiết Sách (View Book Details)
**Feature Name:** View Book Details  
**Actor:** Everyone (no login required)  
**Primary Flow:**
1. User clicks on a book from list
2. System displays: Name, Author, ISBN, Publication Year, Description, Available Quantity, Borrowed Quantity
3. If user is Librarian: System displays borrowing history (Reader, Borrow Date, Due Date)
4. If user is Reader: System shows "Mượn sách" (Borrow Book) button

**Alternative Flows:**
- Book not found → Show 404 error page
- User is Reader and clicks "Mượn sách" → Navigate to borrow flow (2.3.1)

**Error/Edge Cases:**
- Book ID invalid → Show error "Sách không tồn tại"
- Network error → Show error, allow retry

---

### 2.2.5 Sửa & Xóa Sách (Edit & Delete Book)
**Feature Name:** Edit & Delete Book  
**Actor:** Librarian (logged in)  
**Primary Flow - Edit:**
1. Librarian views book details
2. Librarian clicks "Sửa" (Edit)
3. Librarian modifies book information
4. Librarian clicks "Lưu" (Save)
5. System validates and updates
6. System shows success message

**Primary Flow - Delete:**
1. Librarian views book details
2. Librarian clicks "Xóa" (Delete)
3. System shows confirmation dialog
4. Librarian confirms
5. System checks if book has active borrow orders
6. If no active orders: System deletes book
7. System shows success message

**Alternative Flows:**
- Librarian cancels edit → Discard changes, return to view mode
- Librarian cancels delete → Cancel operation

**Error/Edge Cases:**
- Book has active borrow orders → Show error "Không thể xóa sách đang có đơn mượn hoạt động"
- Validation errors on edit → Show specific field errors
- Book not found → Show error "Sách không tồn tại"
- Network error → Show error, allow retry

---

## 2.3 QUẢN LÝ MƯỢN SÁCH (Borrowing Management)

### 2.3.1 Mượn Sách (Độc Giả) (Borrow Book - Reader)
**Feature Name:** Borrow Book Request (Reader)  
**Actor:** Reader (logged in)  
**Primary Flow:**
1. Reader views book details
2. Reader clicks "Mượn Sách" (Borrow Book)
3. System checks conditions:
   - Book is available (quantity > 0)
   - Reader hasn't exceeded max borrow limit (default 5 books)
   - Reader has no unpaid fines
4. If all conditions met: Reader selects borrow period (default 14 days, max 30 days)
5. System creates borrow order with status "Chờ xác nhận" (Pending confirmation)
6. System shows success message

**Alternative Flows:**
- Reader cancels → Return to book details
- Reader selects different borrow period → Update period

**Error/Edge Cases:**
- Book not available (quantity = 0) → Show error "Sách hiện không có sẵn"
- Reader has reached max borrow limit (5 books) → Show error "Bạn đã mượn tối đa số sách cho phép"
- Reader has unpaid fines → Show error "Vui lòng thanh toán các khoản phạt trước khi mượn sách"
- Invalid borrow period (< 1 or > 30 days) → Show validation error
- Book not found → Show error "Sách không tồn tại"
- Network error → Show error, allow retry

---

### 2.3.2 Mượn Sách (Nhân Viên) (Borrow Book - Librarian)
**Feature Name:** Confirm/Reject Borrow Request (Librarian)  
**Actor:** Librarian (logged in)  
**Primary Flow - Approve:**
1. Librarian views list of pending borrow requests
2. Librarian clicks "Xác nhận" (Confirm) on a request
3. System updates borrow order status to "Đã mượn" (Borrowed)
4. System decreases available book quantity
5. System shows success message

**Primary Flow - Reject:**
1. Librarian views list of pending borrow requests
2. Librarian clicks "Từ chối" (Reject) on a request
3. Librarian enters rejection reason (required)
4. System updates borrow order status to "Bị từ chối" (Rejected)
5. System saves rejection reason
6. System shows success message

**Alternative Flows:**
- Librarian cancels rejection → Return to list
- Librarian views request details before deciding → Show full request info

**Error/Edge Cases:**
- Rejection reason is empty → Show validation error "Vui lòng nhập lý do từ chối"
- Book no longer available when confirming → Show error "Sách không còn sẵn"
- Borrow order not found → Show error "Đơn mượn không tồn tại"
- Network error → Show error, allow retry

---

### 2.3.3 Xem Lịch Sử Mượn Sách (View Borrowing History)
**Feature Name:** View Borrowing History  
**Actor:** Reader (logged in)  
**Primary Flow:**
1. Reader navigates to borrowing history page
2. System displays:
   - Currently borrowed books: Name, Author, Borrow Date, Due Date, Days Remaining
   - Returned books: Name, Borrow Date, Return Date
   - Rejected books: Name, Author, Rejection Reason
3. Reader can filter by status: "Chờ xác nhận", "Đang mượn", "Quá hạn", "Đã trả", "Bị từ chối"
4. For books "Đang mượn": Reader can click "Gia hạn" (Extend) or "Xin trả sách" (Request Return)

**Alternative Flows:**
- Reader clicks "Gia hạn" → Extend by 7 days (max 1 extension per book)
- Reader clicks "Xin trả sách" → Navigate to return request flow (2.4.1)
- Reader views rejection reason → Show detailed reason in modal/tooltip

**Error/Edge Cases:**
- Book already extended → Show error "Bạn đã gia hạn sách này rồi"
- Book is overdue → Show warning, still allow extension
- No borrowing history → Show empty state "Bạn chưa mượn sách nào"
- Network error → Show error, allow retry

---

## 2.4 TRẢ SÁCH (Return Books)

### 2.4.1 Yêu Cầu Trả Sách (Return Request)
**Feature Name:** Return Book Request  
**Actor:** Reader (logged in)  
**Primary Flow:**
1. Reader navigates to "Lịch sử mượn sách" (Borrowing History)
2. Reader views list of currently borrowed books
3. Reader clicks "Xin trả sách" (Request Return) on a book
4. System shows confirmation modal
5. Reader confirms
6. System creates return request with status "Chờ xác nhận" (Pending confirmation)
7. System shows success message

**Alternative Flows:**
- Reader cancels confirmation → Close modal, no action
- Reader already has pending return request for this book → Show error "Đã có yêu cầu trả sách chờ xác nhận"

**Error/Edge Cases:**
- Book not in "Đang mượn" status → Show error "Sách này không thể trả"
- Return request already exists → Show error "Đã có yêu cầu trả sách cho đơn mượn này"
- Book not found → Show error "Sách không tồn tại"
- Network error → Show error, allow retry

---

### 2.4.2 Xác Nhận Trả Sách (Confirm Return)
**Feature Name:** Confirm Book Return  
**Actor:** Librarian (logged in)  
**Primary Flow - Normal Return:**
1. Librarian navigates to "Quản lý mượn trả" → Tab "Chờ xác nhận trả" (Manage Borrow/Return → Pending Returns)
2. Librarian views list of pending return requests
3. Librarian receives physical book from reader
4. Librarian clicks "Xác nhận trả" (Confirm Return)
5. Librarian selects book condition: "Bình thường" (Normal)
6. System updates borrow order to "Đã trả" (Returned)
7. System increases available book quantity
8. System decreases borrowed quantity
9. System shows success message

**Primary Flow - Damaged Book:**
1. Steps 1-4 same as above
2. Librarian selects book condition: "Hư hỏng" (Damaged)
3. Librarian selects fine level (required)
4. Librarian enters notes (required, max 500 characters)
5. If book is overdue: System creates "Trả muộn" (Late Return) fine
6. System creates damage fine
7. System updates borrow order to "Đã trả"
8. System shows success message

**Primary Flow - Lost Book:**
1. Steps 1-4 same as above
2. Librarian selects book condition: "Mất" (Lost)
3. Librarian selects fine level (required)
4. Librarian enters notes (required, max 500 characters)
5. System creates lost book fine
6. System updates borrow order to "Đã trả"
7. System shows success message

**Alternative Flows:**
- Librarian cancels → Return to list
- Book is overdue and damaged → Create both late return fine and damage fine

**Error/Edge Cases:**
- Book condition not selected → Show validation error
- Fine level not selected (when required) → Show validation error
- Notes empty or > 500 characters (when required) → Show validation error
- Return request not found → Show error "Yêu cầu trả sách không tồn tại"
- Book condition doesn't match physical book → Librarian can change selection before confirming
- Network error → Show error, allow retry

---

## 2.5 QUẢN LÝ NỢ & PHẠT (Fine Management)

### 2.5.1 Quản lý mức phạt (Fine Level Management)
**Feature Name:** Fine Level Management  
**Actor:** Admin (logged in)  
**Primary Flow:**
1. Admin views fine level list in table format
2. Admin can edit fine levels directly in table
3. Admin clicks "Thêm mức phạt" (Add Fine Level)
4. Admin enters: Fine Name, Amount, Fine Date
5. System validates and saves
6. System shows success message

**Alternative Flows:**
- Admin edits existing fine level → Update in place
- Admin cancels adding → Return to list view

**Error/Edge Cases:**
- Fine name is empty or > 25 characters → Show validation error
- Amount <= 0 or not a number → Show validation error
- Invalid date format → Show validation error
- Fine level in use by existing fines → Show warning before delete
- Network error → Show error, allow retry

---

### 2.5.2 Xem & Thanh Toán Khoản Phạt (Độc Giả) (View & Pay Fine - Reader)
**Feature Name:** View & Pay Fine (Reader)  
**Actor:** Reader (logged in)  
**Primary Flow:**
1. Reader navigates to fines page
2. System displays unpaid fines: Reason, Amount, Fine Date, Status
3. Reader selects a fine with status "Chưa thanh toán" (Unpaid)
4. Reader pays via bank transfer
5. Reader clicks "Đã thanh toán" (Paid)
6. System updates fine status to "Chờ xác nhận" (Pending confirmation)
7. System shows success message

**Alternative Flows:**
- Reader has no fines → Show empty state "Bạn không có khoản phạt nào"
- Reader views fine details → Show full information

**Error/Edge Cases:**
- Fine already paid → Show error "Khoản phạt đã được thanh toán"
- Fine not found → Show error "Khoản phạt không tồn tại"
- Network error → Show error, allow retry

---

### 2.5.3 Xem & Thanh Toán Khoản Phạt (Nhân Viên) (View & Pay Fine - Librarian)
**Feature Name:** Confirm/Reject Fine Payment (Librarian)  
**Actor:** Librarian (logged in)  
**Primary Flow - Approve Payment:**
1. Librarian views list of fines with status "Chờ xác nhận" (Pending confirmation)
2. Librarian views fine details
3. Librarian verifies payment amount matches
4. Librarian clicks "Đã thanh toán" (Paid)
5. System updates fine status to "Đã thanh toán" (Paid)
6. System shows success message

**Primary Flow - Reject Payment:**
1. Steps 1-3 same as above
2. Librarian clicks "Từ chối" (Reject)
3. Librarian enters rejection reason (required)
4. System updates fine status to "Từ chối" (Rejected)
5. System saves rejection reason
6. System shows success message

**Alternative Flows:**
- Librarian cancels rejection → Return to list
- Payment amount doesn't match → Librarian rejects with reason

**Error/Edge Cases:**
- Rejection reason is empty → Show validation error
- Fine not found → Show error "Khoản phạt không tồn tại"
- Fine already processed → Show error "Khoản phạt đã được xử lý"
- Network error → Show error, allow retry

---

## 2.6 QUẢN LÝ NGƯỜI DÙNG (User Management)

### 2.6.1 Danh Sách Người Dùng (User List)
**Feature Name:** User List Management  
**Actor:** Admin (logged in)  
**Primary Flow:**
1. Admin navigates to user management page
2. System displays: Email, Name, Role (Reader/Librarian/Admin), Join Date, Status (Active/Disabled)
3. Admin can search by email/name
4. Admin can filter by role
5. Admin can enable/disable accounts
6. System updates account status
7. System shows success message

**Alternative Flows:**
- Admin searches for specific user → Filter results
- Admin filters by role → Show only selected role
- Admin enables disabled account → Account becomes active
- Admin disables active account → Account becomes disabled

**Error/Edge Cases:**
- User not found → Show "Không tìm thấy người dùng"
- Attempting to disable own account → Show error "Không thể vô hiệu hóa tài khoản của chính mình"
- Network error → Show error, allow retry

---

### 2.6.2 Gán Vai Trò (Assign Roles)
**Feature Name:** Assign User Roles  
**Actor:** Admin (logged in)  
**Primary Flow:**
1. Admin views user list
2. Admin selects a user
3. Admin changes user role (Reader/Librarian/Admin)
4. System validates role change
5. System updates user role
6. System shows success message

**Alternative Flows:**
- Admin cancels role change → Discard changes
- Admin assigns same role → No change needed

**Error/Edge Cases:**
- Attempting to change own role → Show error "Không thể thay đổi vai trò của chính mình" (or allow with confirmation)
- Invalid role → Show validation error
- User not found → Show error "Người dùng không tồn tại"
- Network error → Show error, allow retry

---

## 2.7 BÁO CÁO & THỐNG KÊ (Reports & Statistics)

### 2.7.1 Báo Cáo Tổng Quan (Dashboard)
**Feature Name:** Dashboard Overview  
**Actor:** Admin, Librarian (logged in)  
**Primary Flow:**
1. User (Admin/Librarian) navigates to dashboard
2. System displays:
   - Total books: Available / Borrowed / Lost / Damaged
   - Total readers: Active / Disabled
   - Today's borrow orders count
   - Top 5 most popular books
   - List of readers with overdue books
3. User can view real-time statistics

**Alternative Flows:**
- User clicks on a statistic → Navigate to detailed report
- User refreshes page → Update statistics

**Error/Edge Cases:**
- No data available → Show empty states for each section
- Network error loading statistics → Show error, allow retry
- Database connection issue → Show error message

---

### 2.7.2 Báo Cáo Chi Tiết (Detailed Reports)
**Feature Name:** Detailed Reports  
**Actor:** Admin, Librarian (logged in)  
**Primary Flow:**
1. User navigates to reports page
2. User selects report type:
   - Book Report: Total books, status, borrow count
   - Borrow/Return Report: Counts by day/month/quarter
   - Fine Report: Total fine revenue, overdue readers
   - Lost/Damaged Book Report: Books needing replacement
3. User selects time range (Day, Week, Month, Quarter, Year)
4. System generates report
5. User can export report to CSV
6. System downloads CSV file

**Alternative Flows:**
- User changes time range → Regenerate report
- User exports different report type → Generate new CSV
- User views report without exporting → Display on screen

**Error/Edge Cases:**
- No data for selected time range → Show "Không có dữ liệu trong khoảng thời gian này"
- Invalid time range → Show validation error
- CSV export fails → Show error, allow retry
- Network error → Show error, allow retry

---

## Summary

**Total Features Identified:** 20 features

**By Category:**
- Account Management: 3 features
- Book Management: 5 features
- Borrowing Management: 3 features
- Return Management: 2 features
- Fine Management: 3 features
- User Management: 2 features
- Reports & Statistics: 2 features

**By Actor:**
- Everyone (no login): 2 features
- Reader: 6 features
- Librarian: 8 features
- Admin: 4 features

All features have been analyzed with primary flows, alternative flows, and error/edge cases documented.
