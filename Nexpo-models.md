## New Model

### User

```js
const User = {
  username: String,
  firstName: String,
  lastName: String,
  email: String,
  foodPreferences: String,
  many_to_many: {
    roles: Role
  }
}

const Role = {
  type: String,
  many_to_many: {
    users: User
  }
}

const CompanyRepresentative = {
  password: String
}
```

### Student

```js

const Student = {
  resumeEn: String,
  resumeSv: String,
  has_one: {
    programme: Programme
  },
  has_many: {
    studentSessions: StudentSession,
    applications: Application
  }
}
```

### Company
```js
const Company = {
  name: String,
  logoUrl: String,
  description: String,
  website: String,
  has_many: {
    studentSessions: StudentSession,
    desiredProgrammes: DesiredProgramme,
    applications: Application,
    timeSlots: CompanyTimeSlot
  },
  many_to_many: {
    jobOffers: JobOffer,
    industries: Industry,
  }
}

const JobOffer = {
  type: String,
  many_to_many: {
    companies: Company
  }
}

const Industry = {
  name: String,
  many_to_many: {
    companies: Company
  }
}

const CompanyTimeSlot = {
  start: Date,
  end: Date,
  used: Boolean
}
```

### Student <--> Company 
```js
const StudentSession = {
  start: Date,
  end: Date,
  belongs_to: {
    company: Company,
    student: Student
  }
}

const Programme = {
  code: String,
  name: String,
  belongs_to: {
    // None or Student?
  }
}

const DesiredProgramme = {
  has_one: {
    programme: Programme,
  },
  belongs_to: {
    company: Company
  }
}

const Application = {
  motivation: Text,
  accepted: Boolean,
  belongs_to: {
    company: Company,
    student: Student
  }
}
```

## Old Model

### User
```js
const User = {
  firstName: String,  // required: Please fill in your first name
  lastName: String,   // required: Please fill in your last name
  displayName: String,
  email: String,      // Please fill a valid email address
  username: {
    type: String,
    unique: 'Username already exists',
    required: 'Please fill in a username',
  },
  program: String,
  phone: String,
  foodpref: String,
  password: String,
  salt: String,
  profileImageURL: String,  // default: '/img/profile/default.png'
  provider: String,         // required: Provider is required
  providerData: {},
  additionalProvidersData: {},
  roles: {
    type: [{
      type: String,
      enum: ['user', 'admin']
    }],
    default: ['user'],
    required: 'Please provide at least one role'
  },
  resetPasswordToken: String,
  resetPasswordExpires: Date
}
```

### Student
```js
const Student = {
  name: String, // required: Please fill Student name
  assignment: String,
  education: String,
  profile: String,
  user: User
}
```

### Application
```js
const Application = {
  name: String,       // required
  year: String,       // default: true
  companies: [{
    name: String,
    motivation: String,
    resumeLanguage: String,
    htmlPdfLink: String
  }],
  resume: {
    swedishLink: String,
    englishLink: String
  },
  phone: String,      // default: true
  email: String,      // default: true
  times: [{ day: String, hour: [ Number ] }],
  program: String,    // default: true
  user: User
}
```

### Applicationsetting
```js
const Applicationsetting = {
  startdate: Date,        // required: Please fill the start date for the application period
  enddate: Date,          // required: Please fill the end date for the application period
  terminatedate: Date,    // required: Please fill the date of termination for this setting
  frontpagehtml: String,  // required: Please fill HTML code for front page
  meetingtime: String,
  name: String,           // required: Please fill Applicationsetting name
  active: Boolean,        // default: false
  user: User
}
```

### Company
```js
const Company = {
  name: String, // required: Please fill Company name
  facility: String,
  profileImageURL: String,
  description: String,
  weOffer: [String],
  desiredProgramme: [{ type: String }],
  branch: [{ type: String }],
  whyStudentSession: String,
  didYouKnow: String,
  website: String,
  language: String,
  wednesday: {
    hasMeetings: Boolean,
    meetingLength: Number,
    starttime: String,
    endtime: String,
    lunchstart: String,
    lunchend: String
  },
  thursday: {
    hasMeetings: Boolean,
    meetingLength: Number,
    starttime: String,
    endtime: String,
    lunchstart: String,
    lunchend: String
  },
  meetings: [{
    student: {
      id: Application,
      name: String
    },
    startTime: String,
    endTime: String,
    day: String,
    forced: Boolean,
    fixed: Boolean
  }],
  chosenStudents: [Application],
  active: Boolean,
  gasqueTickets: Number,
  drinkTickets: Number,
  user: User
}
```

### Taskgroup
```js
const Taskgroup = {
  name: String, // required: Please fill Taskgroup name
  engname: String, // required: Please fill the english Taskgroup name
  description: String,
  tasks: [ { name: String, quantity: Number, description: String } ],
  taskperiod: { start: Date, end: Date },
  applicationperiod: { start: Date, end: Date },
  active: Boolean,
  user: User
}
```

### Taskapplication
```js
const Taskapplication = {
  name: String,       // required: Please fill the applicants name
  program: String,    // required: Please fill the applicants program
  year: String,       // required: Please fill the applicants year
  email: String,      // required: Please fill the applicants email
  phone: String,      // required: Please fill the applicants phone
  tshirtsize: String, // required: Please fill the applicants tshirtsize
  foodpref: String,
  motivation: String, // required: Please fill the applicants motivation
  heardvia: String,   // required: Please fill in where you heard about arkad
  availability: {
    type: String,
    default: 'Always',
    required: 'Please fill the applicants availability during arkad',
  },
  choices: [{ order: Number, choice: String }],
  internationalStudent: Boolean, // required: Please fill if the applicant is a international student
  driverLicense: Boolean,   // required: Please fill if the applicant has a driver license
  attendGasque: Boolean,    // required: Please fill if the applicant can attend the gasque
  attendKickoff: Boolean,   // required: Please fill if the applicant can attend the host kickoff
  assignedCompany: String,
  chosenCompanies: [{
    name: String,
    order: Number
  }],
  assignedTask: String,
  point: Number,
  taskgroup: Taskgroup,
  user: User
}
```

### Mailtemplate
```js
const Mailtemplate = {
  name: String, // required: Please fill Mailtemplate name
  subject: String,
  content: String,
  signature: String,
  user: User
}
```

### Banquet
```js
const Banquet = {
  name: String,       // required: Please fill Banquet name
  textNonpaying: String,
  textPaying: String,
  location: String,
  capacity: Number,
  buffer: Number,
  date: Date,         // required: Please fill Banquet date
  starttime: String,  // required: Please fill starttime for Banquet
  endtime: String,    // required: Please fill endtime for Banquet
  tables: [{
    name: String,
    quantity: Number,
    description: String
  }],
  active: Boolean,    // required: Please fill status of the Banquet
  thankyoumail: Mailtemplate,
  reservmail: Mailtemplate,
  paymentreceivedmail: Mailtemplate,
  paymentinformationmail: Mailtemplate,
  unregisteredmail: Mailtemplate,
  seatofferedmail: Mailtemplate,
  user: User
}
```

### GasqueReservation
```js
const GasqueReservation = {
  name: String,         // required: Please fill in your name
  email: String,
  phone: String,
  program: String,
  company: String,
  title: String,
  membership: String,   // required: Membership has to be chosen
  drinkpackage: String, // required: Drink package has to be chosen
  foodpref: [String],
  other: String,
  gender: String,       // required: Please fill in your gender
  desiredPrograms: [String],
  price: Number,
  payed: Boolean,
  ocr: String,          // default: YOUR_NAME
  confirmed: Boolean,
  honorary: Boolean,
  enrolled: Boolean,
  reserve: Boolean,
  pending: Boolean,
  pendingdeadline: Date,
  user: User
}
```

### Tableplanning
```js
const Tableplanning = {
  name: String, // required: Please fill Tableplanning name
  tables: [{
    nbrSeats: Number,
    name: String,
    seats: [{
      nbr: Number,
      name: String,
      company: String,
      matched: Number,
      gender: String,
      id: GasqueReservation
    }]
  }],
  user: User
}
```

### Arkadevent
```js
const Arkadevent = {
  name: String,         // required: Please fill in a name for the event.
  photo: String,
  data: {},
  location: String,     // required: Please fill in a location for the event.
  language: String,     // required: Please pick a language for the event.
  description: String,  // required: Please fill in a description for the event.
  seatstaken: Number,
  nrofseats: Number,    // required: Please fill in the maximum number of seats.
  foodserved: Boolean,
  typeoffood: String,
  date: Date,                 // required: Pick a date for the event.
  starttime: Date,            // required: Pick a start time for the event.
  endtime: Date,              // required: Pick an end time for the event.
  lastregistrationdate: Date, // required: Pick a last registration date for the event.
  registeredmail: Mailtemplate,
  reservmail: Mailtemplate,
  unregisteredmail: Mailtemplate,
  seatofferedmail: Mailtemplate,
  public: Boolean,
  reservationopen: Boolean,
  eventURL: String,          // default: process.env.HOST_URL + "/reservations/create/"
  user: User
}
```

### EventReservation
```js
const EventReservation = {
  name: String,     // required: Please fill Reservation name
  program: String,  // required: Please fill program
  year: String,     // required: Please fill year
  email: String,    // required: Please fill the email
  phone: String,    // required: Please fill the phonenumber
  foodpref: [String],
  other: String,
  showedup: Boolean,
  arkadevent: Arkadevent,
  enrolled: Boolean,
  standby: Boolean,
  pending: Boolean,
  offer: Date,
  user: User
}
```