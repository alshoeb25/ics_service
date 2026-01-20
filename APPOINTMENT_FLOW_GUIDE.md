# Complete Appointment Booking & View Flow - Test Guide

## Overview
This document outlines the complete flow for:
1. Creating a booking (appointment)
2. Viewing appointment details via ID at `localhost:3000/appointment/{id}`
3. Downloading the PDF confirmation

---

## Step-by-Step Instructions

### 1. **Create a Booking**

Navigate to `http://localhost:3000/appointment`

Follow the 6-step booking wizard:
- **Step 1**: Select Service Category (e.g., Passport, Visa, etc.)
- **Step 2**: Select Application Center (e.g., Delhi, Mumbai, etc.)
- **Step 3**: Enter Applicant Information
  - First Name, Last Name
  - Gender, Date of Birth
  - Nationality, Passport Number, Passport Expiry
  - Contact Number, Email Address
- **Step 4**: Confirm Applicant Details
- **Step 5**: Select Date & Time Slot
  - Pick a future date
  - Choose an available time slot
- **Step 6**: Review and Confirm Booking

### 2. **After Successful Booking**

You will see the success screen showing:
- ✅ **Appointment ID** (e.g., `APT123456789`)
- Appointment Date & Time
- Service, Center, and Counter Information
- Two action buttons:
  1. **Download PDF** - Downloads the appointment confirmation
  2. **View Details** - Navigates to appointment details page
  3. **Book Another** - Resets form to book another appointment

### 3. **Navigate to Appointment Details Page**

Click **"View Details"** button or manually navigate to:
```
http://localhost:3000/appointment/{appointmentId}
```

Example: `http://localhost:3000/appointment/1`

### 4. **View Appointment Details**

The appointment details page displays:

#### **Appointment Information Section**
- Appointment ID
- Service Title
- Status (Scheduled, Completed, Cancelled, No-Show)

#### **Date & Time Section**
- Appointment Date (formatted as: Monday, January 20, 2026)
- Time Slot (e.g., 09:00 - 09:30)
- Booked On (timestamp when appointment was created)

#### **Verification Center Section**
- Center Name
- City
- Full Address
- Counter Name/Number

#### **Actions Section**
- **Download Confirmation** button to download PDF

#### **Important Notice**
- Reminders about arriving early
- Required documents
- Counter information

### 5. **Download PDF**

Click the **"Download Confirmation"** button to:
- Generate a formatted PDF with appointment details
- Download to your device
- File naming: `appointment-{appointmentId}-{date}.pdf`

---

## API Endpoints Used

### Booking Creation
```
POST /api/booking/create
```
**Request Body:**
```json
{
  "serviceId": 1,
  "centerId": 4,
  "date": "2026-01-26",
  "slotId": 1,
  "userDetails": {
    "gender": "Male",
    "dateOfBirth": "1990-01-15",
    "nationality": "Indian",
    "passportNo": "A1234567",
    "passportExpiry": "2030-12-31",
    "phoneNo": "+27123456789"
  }
}
```

**Response:**
```json
{
  "success": true,
  "booking_id": 15,
  "appointment_id": 23,
  "confirmation": {
    "appointment_id": "23",
    "service_title": "Passport Renewal",
    "center_name": "Consulate General of India, Johannesburg",
    "booked_date": "2026-01-26",
    "start_time": "09:00:00",
    "end_time": "09:30:00",
    "counter_name": "Counter A",
    "client_name": "John Doe",
    "user_email": "john@example.com",
    "client_phone": "+27123456789"
  }
}
```

### Get Appointment Details
```
GET /api/appointments/{appointmentId}
```

**Response:**
```json
{
  "success": true,
  "appointment": {
    "appointment_id": "23",
    "appointment_date": "2026-01-26",
    "appointment_status": "scheduled",
    "service_name": "Passport Renewal",
    "service_title": "Passport Renewal",
    "center_name": "Consulate General of India, Johannesburg",
    "city": "Johannesburg",
    "address": "123 Main Street",
    "counter_name": "Counter A",
    "start_time": "09:00:00",
    "end_time": "09:30:00",
    "created_at": "2026-01-20 10:00:00",
    "user_id": 1
  }
}
```

### Download PDF
```
GET /api/booking/{bookingId}/download
```
Returns a PDF file with appointment confirmation

---

## Frontend Components

### Appointment Booking Page
- **File**: `src/app/appointment/page.tsx`
- **Route**: `/appointment`
- **Features**:
  - 6-step booking wizard
  - Service, center, and time slot selection
  - Applicant information collection
  - Success screen with appointment ID

### Appointment Details Page
- **File**: `src/app/appointment/[id]/page.tsx`
- **Route**: `/appointment/{id}`
- **Features**:
  - Displays full appointment details
  - Download PDF button
  - Back navigation
  - User authentication required
  - Ownership verification (user can only see their own appointments)

---

## API Client Methods

### `src/lib/php-api-client.ts`

**Book Appointment:**
```typescript
async bookAppointment(payload: {
  serviceId: number;
  centerId: number;
  date: string;
  slotId: number;
  userDetails: object;
}): Promise<any>
```

**Get Appointment Details:**
```typescript
async getAppointment(appointmentId: string): Promise<any>
```

**Get My Appointments:**
```typescript
async getMyAppointments(): Promise<any>
```

---

## Data Flow Diagram

```
User fills booking form
       ↓
User clicks "Confirm Booking"
       ↓
POST /api/booking/create
       ↓
Backend creates appointment & booking records
       ↓
Returns: appointment_id, booking_id, confirmation data
       ↓
Frontend displays success screen
       ↓
User clicks "View Details" or manually navigates to /appointment/{id}
       ↓
GET /api/appointments/{id}
       ↓
Backend fetches appointment details with ownership verification
       ↓
Frontend displays appointment details page
       ↓
User can download PDF or go back to dashboard
```

---

## Testing Checklist

- [ ] Successfully complete booking through all 6 steps
- [ ] Appointment ID is displayed on success screen
- [ ] "View Details" button navigates to appointment page
- [ ] Appointment details page loads correctly
- [ ] All appointment information is displayed properly
- [ ] "Download Confirmation" button downloads PDF
- [ ] PDF contains all appointment information
- [ ] Cannot view other users' appointments (403 error)
- [ ] Redirect to login if not authenticated
- [ ] All field names match (service_title, center_name, etc.)

---

## Troubleshooting

### Issue: "Appointment not found" error
**Solution**: 
- Verify the appointment ID is correct
- Check that you're logged in with the correct user account
- Ensure the appointment belongs to the logged-in user

### Issue: PDF doesn't download
**Solution**:
- Check browser console for errors
- Verify PDF endpoint is working: `GET /api/booking/{bookingId}/download`
- Check file permissions in backend

### Issue: Empty appointment details
**Solution**:
- Verify database has appointment records
- Check appointment table structure
- Ensure joins in `getAppointmentDetails` are correct

---

## Database Schema Requirements

### `appointment` table
- `appointment_id` (PK)
- `booked_by` (FK to user.user_id)
- `booked_for_service` (FK to service.service_id)
- `at_counter` (FK to counter.counter_id)
- `appointment_date`
- `slot`
- `appointment_status`
- `created_at`
- `updated_at`

### `booking` table
- `booking_id` (PK)
- `booked_date`
- `booked_slot`
- `appointment` (FK to appointment.appointment_id)
- `created_at`

### `time_slots` table
- `slot_id` (PK)
- `start_time`
- `end_time`
- `duration`
- `is_active`

---

## Summary

The complete appointment booking and viewing flow is fully implemented:

✅ Users can book appointments through a 6-step wizard
✅ Booking response includes appointment ID
✅ Users can navigate to appointment details page
✅ Appointment details are fetched via API with proper authentication
✅ PDF can be downloaded from the details page
✅ All field names are properly mapped between backend and frontend
✅ Ownership verification prevents unauthorized access
