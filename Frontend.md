Hier ist die Dokumentation für das Frontend deines Projekts, das mit Next.js und MUI Joy UI erstellt wurde.

# Frontend Dokumentation

## Übersicht

Das Frontend deines Projekts bietet eine Benutzeroberfläche zur Verwaltung und Anzeige von Geschäftsreisen. Es wurde mit Next.js und der MUI Joy UI Component Library erstellt.

## Seiten und Komponenten

### Home Page (`app/page.js`)

**Beschreibung:**
Die Startseite zeigt eine Übersicht aller verfügbaren Geschäftsreisen und ermöglicht die Suche nach Reisen sowie das Hinzufügen neuer Reisen.

**Code:**

```javascript
'use client';
import CardComponent from "./(components)/Card";
import Typography from '@mui/joy/Typography';
import Input from '@mui/joy/Input';
import Button from '@mui/joy/Button';
import Add from '@mui/icons-material/Add';
import { useState, useEffect } from 'react';
import CircularProgress from '@mui/joy/CircularProgress';
import ModalForm from "./(components)/ModalForm";
import DarkModeButton from "./(components)/DarkModeButton";
import Navbar from "./(components)/Navbar";

export default function Home() {
  const [trips, setTrips] = useState();

  useEffect(() => {
    fetch('/api')
        .then(response => response.json())
        .then(data => {
            console.log(data.businessTrips);
            setTrips(data.businessTrips);
        })
        .catch(error => console.error(error));
  }, []);

  return (
    <>
      <Navbar/>
      <main className="px-24">
        <div className="w-full h-[35vh] flex items-center content-center justify-center flex-col">
          <div className="w-3/5 mb-16 text-center">
            <div className="flex justify-center">
              <Typography className="mb-3" level="h1">Your workation starts here...</Typography><h1 className='text-4xl'> 🏝️</h1>
            </div>
            <Typography className="" level="body-md">Are you bored of the same office everyday? Start getting productive outside of your office and book a trip with your team. The cocktails on the beach are waiting for you. </Typography>
          </div>
          <div className="flex flex-row justify-center items-center">
            <Input className="w-[30vw] rounded-2xl h-10 mr-5" placeholder="Search for a trip" sx={{bgcolor: 'background.level1'}}/>
            <ModalForm />
          </div>
        </div>
        <div className="flex flex-wrap justify-center">
          {trips ? trips.map((trip, index) => (
            <CardComponent
              key={index}
              id={trip.id}
              title={trip.title}
              location={trip.destination}
              image={trip.image}
              price={trip.budget}
            />
          )) : (
            <div className='w-full h-full flex justify-center content-center items-center'>
              <CircularProgress />
            </div>
          )}
        </div>
      </main>
    </>
  );
}
```

**Beschreibung der Komponenten:**
- **Navbar**: Die Navigationsleiste der Anwendung.
- **CardComponent**: Zeigt eine Karte für jede Geschäftsreise an.
- **ModalForm**: Ein Modal-Formular zum Hinzufügen neuer Geschäftsreisen.
- **CircularProgress**: Zeigt einen Ladeindikator an, wenn die Daten geladen werden.

### Trip Detail Page (`app/trip/[id]/page.js`)

**Beschreibung:**
Diese Seite zeigt die Details einer spezifischen Geschäftsreise basierend auf der `id`, die in der URL übergeben wird.

**Code:**

```javascript
'use client';
import { useState, useEffect } from 'react';
import React from 'react';
import { Box } from '@mui/material';
import CircularProgress from '@mui/joy/CircularProgress';
import Breadcrumbs from '@mui/joy/Breadcrumbs';
import Link from '@mui/joy/Link';
import Typography from '@mui/joy/Typography';
import DarkModeButton from '@/app/(components)/DarkModeButton';
import Navbar from '@/app/(components)/Navbar';
import PublicRoundedIcon from '@mui/icons-material/PublicRounded';
import CardCover from '@mui/joy/CardCover';
import CardContent from '@mui/joy/CardContent';
import Card from '@mui/joy/Card';
import MonetizationOnRoundedIcon from '@mui/icons-material/MonetizationOnRounded';
import { PieChart } from '@mui/x-charts/PieChart';
import Slider from '@mui/joy/Slider';
import FormControl from '@mui/joy/FormControl';
import FormLabel from '@mui/joy/FormLabel';
import Alert from '@mui/joy/Alert';

function valueText(value) {
  return `${value}CHF`;
}

const pieParams = { height: 300, margin: { right: 5 } };

export default function Trip({ params }) {
  const [trip, setTrip] = useState();
  const [budgetLine, setBudgetLine] = useState(false);

  const [sliderData, setSliderData] = useState({
    accomodation: 500,
    food: 850,
    transport: 500
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setSliderData({
      ...sliderData,
      [name]: value
    });
  };

  useEffect(() => {
    if (sliderData.accomodation + sliderData.food + sliderData.transport > trip?.budget) {
      setBudgetLine(true);
    } else {
      setBudgetLine(false);
    }
  }, [sliderData, trip?.budget]);

  useEffect(() => {
    fetch('/api/' + params.id)
      .then(response => response.json())
      .then(data => {
        console.log(data.businessTrips);
        setTrip(data);
      })
      .catch(error => console.error(error));
  }, []);

  return (
    <Box className="w-full h-screen">
      <Navbar />
      <div className='p-0 m-0 pl-3'>
        <Breadcrumbs aria-label="breadcrumbs" size="md">
          <Link color="neutral" href="/">Home</Link>
          <Typography>{trip?.title}</Typography>
        </Breadcrumbs>
      </div>

      {trip ? (
        <Box className='w-full p-24'>
          <div className='flex justify-evenly'>
            <div className='w-[30vw]'>
              <div className='flex mt-10'>
                <Typography sx={{ typography: { xs: 'h3', md: 'h2', lg: 'h1' } }} variant="soft">{trip.title}</Typography>
              </div>
              <div className='flex mt-2 mb-12'>
                <Typography startDecorator={<MonetizationOnRoundedIcon />} level="title-lg" variant="plain">{trip.budget}</Typography>
              </div>
              <div className='flex'>
                <Typography variant="plain" sx={{ typography: { xs: 'body-sm', md: 'body-sm', lg: 'body-lg' } }}>
                  Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
                </Typography>
              </div>
            </div>

            <div className='flex content-center flex-wrap'>
              <Card component="li" sx={{ minWidth: 300, flexGrow: 1 }} className='h-[50vh] w-[35vw] flex content-center'>
                <CardCover>
                  <img src={trip.image} loading="lazy" alt="" />
                </CardCover>
                <CardContent>
                  <Typography className='mix-blend-difference' style={{ color: 'white' }} startDecorator={<PublicRoundedIcon />} level="h4" variant="plain">{trip.destination}</Typography>
                </CardContent>
              </Card>
            </div>
          </div>

          <div className='mt-14 w-full'>
            <div className='flex w-full'>
              <Typography sx={{ typography: { xs: 'h3', md: 'h2', lg: 'h1' } }} variant="soft">The Budget in detail</Typography>
            </div>
            <div className='w-full mt-5'>
              <Typography level='title-lg'>Budget: {trip.budget} CHF</Typography>
              <Typography level='title-lg' color={budgetLine ? 'danger' : 'success'} variant="plain">Current Cost: {sliderData.transport + sliderData.accomodation + sliderData.food} CHF</Typography>
            </div>

            <div className='w-full flex justify-evenly mt-20 items-center'>
              <div className='w-[30rem]'>
                <PieChart
                  series={[
                    {
                      data: [
                        { id: 0, value: sliderData.food, label: 'Food' },
                        { id: 1, value: sliderData.transport, label: 'Transport' },
                        { id: 2, value: sliderData.ac

comodation, label: 'Accomodation' },
                      ],
                      highlightScope: { faded: 'global', highlighted: 'item' },
                      faded: { innerRadius: 30, additionalRadius: -30, color: 'gray' },
                      innerRadius: 30,
                      outerRadius: 100,
                      paddingAngle: 5,
                      cornerRadius: 5,
                      startAngle: 0,
                      endAngle: 360,
                      cx: 150,
                      cy: 150,
                    }
                  ]}
                  {...pieParams}
                />
              </div>
              <div className='w-80'>
                <FormControl>
                  <FormLabel>Accomodation <p className='text-xl'>🛏️</p></FormLabel>
                  <Slider
                    name='accomodation'
                    onChange={handleChange}
                    value={sliderData.accomodation}
                    aria-label="Small steps"
                    defaultValue={500}
                    getAriaValueText={valueText}
                    step={trip?.budget / 100}
                    min={0}
                    max={trip?.budget}
                    valueLabelDisplay="on"
                    sx={{ selectedColor: 'success.700' }}
                  />
                </FormControl>
                <FormControl>
                  <FormLabel>Food<p className='text-xl'>🥡</p></FormLabel>
                  <Slider
                    name='food'
                    onChange={handleChange}
                    value={sliderData.food}
                    aria-label="Small steps"
                    defaultValue={500}
                    getAriaValueText={valueText}
                    step={trip?.budget / 100}
                    min={0}
                    max={trip?.budget}
                    valueLabelDisplay="auto"
                  />
                </FormControl>
                <FormControl>
                  <FormLabel>Transport <p className='text-xl'>✈️</p></FormLabel>
                  <Slider
                    name='transport'
                    onChange={handleChange}
                    value={sliderData.transport}
                    aria-label="Small steps"
                    defaultValue={500}
                    getAriaValueText={valueText}
                    step={trip?.budget / 100}
                    min={0}
                    max={trip?.budget}
                    valueLabelDisplay="auto"
                  />
                </FormControl>
                {budgetLine ? (
                  <Alert color="danger" size="md" variant="outlined">
                    You are over the budget
                  </Alert>
                ) : null}
              </div>
            </div>
          </div>
        </Box>
      ) : (
        <div className='w-full h-screen flex justify-center content-center items-center'>
          <CircularProgress />
        </div>
      )}
    </Box>
  );
}
```

**Beschreibung der Komponenten:**
- **Navbar**: Die Navigationsleiste der Anwendung.
- **Breadcrumbs**: Zeigt den Navigationspfad an.
- **Card**: Zeigt die Details der Reise, einschließlich Bild und Zielort.
- **PieChart**: Zeigt die Budgetverteilung für Unterkunft, Verpflegung und Transport an.
- **Slider**: Ermöglicht die Anpassung der Budgetverteilung.
- **Alert**: Zeigt eine Warnung an, wenn das Budget überschritten wird.
- **CircularProgress**: Zeigt einen Ladeindikator an, wenn die Daten geladen werden.

## Komponenten

### CardComponent (`app/(components)/Card.js`)

**Beschreibung:**
Eine Karte, die die Details einer Geschäftsreise anzeigt.

**Props:**
- `id`: Die ID der Reise.
- `title`: Der Titel der Reise.
- `location`: Der Zielort der Reise.
- `image`: Das Bild der Reise.
- `price`: Das Budget der Reise.

**Code:**

```javascript
import React from 'react';
import Card from '@mui/joy/Card';
import CardCover from '@mui/joy/CardCover';
import CardContent from '@mui/joy/CardContent';
import Typography from '@mui/joy/Typography';
import { useRouter } from 'next/router';

export default function CardComponent({ id, title, location, image, price }) {
  const router = useRouter();

  const handleClick = () => {
    router.push(`/trip/${id}`);
  };

  return (
    <Card onClick={handleClick} sx={{ minWidth: 300, margin: 2 }}>
      <CardCover>
        <img src={image} loading="lazy" alt="" />
      </CardCover>
      <CardContent>
        <Typography level="h2" variant="solid">{title}</Typography>
        <Typography>{location}</Typography>
        <Typography>{price} CHF</Typography>
      </CardContent>
    </Card>
  );
}
```

### ModalForm (`app/(components)/ModalForm.js`)

**Beschreibung:**
Ein Modal-Formular zum Hinzufügen neuer Geschäftsreisen.

**Code:**

```javascript
import React, { useState } from 'react';
import Modal from '@mui/joy/Modal';
import ModalDialog from '@mui/joy/ModalDialog';
import Typography from '@mui/joy/Typography';
import Button from '@mui/joy/Button';
import Input from '@mui/joy/Input';

export default function ModalForm() {
  const [open, setOpen] = useState(false);
  const [formData, setFormData] = useState({
    title: '',
    destination: '',
    image: '',
    budget: ''
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({
      ...formData,
      [name]: value
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    // Hier die Logik zum Absenden des Formulars einfügen
    setOpen(false);
  };

  return (
    <>
      <Button variant="solid" onClick={() => setOpen(true)} startDecorator={<Add />}>
        Add Trip
      </Button>
      <Modal open={open} onClose={() => setOpen(false)}>
        <ModalDialog>
          <Typography level="h4" mb={2}>Add a new trip</Typography>
          <form onSubmit={handleSubmit}>
            <Input name="title" placeholder="Title" onChange={handleChange} required />
            <Input name="destination" placeholder="Destination" onChange={handleChange} required />
            <Input name="image" placeholder="Image URL" onChange={handleChange} required />
            <Input name="budget" placeholder="Budget" type="number" onChange={handleChange} required />
            <Button type="submit">Submit</Button>
          </form>
        </ModalDialog>
      </Modal>
    </>
  );
}
```

### Navbar (`app/(components)/Navbar.js`)

**Beschreibung:**
Die Navigationsleiste der Anwendung.

**Code:**

```javascript
import React from 'react';
import AppBar from '@mui/joy/AppBar';
import Toolbar from '@mui/joy/Toolbar';
import Typography from '@mui/joy/Typography';
import DarkModeButton from './DarkModeButton';

export default function Navbar() {
  return (
    <AppBar>
      <Toolbar>
        <Typography level="h4" component="div" sx={{ flexGrow: 1 }}>
          Workation
        </Typography>
        <DarkModeButton />
      </Toolbar>
    </AppBar>
  );
}
```

### DarkModeButton (`app/(components)/DarkModeButton.js`)

**Beschreibung:**
Ein Button zum Umschalten zwischen hellem und dunklem Modus.

**Code:**

```javascript
import React from 'react';
import IconButton from '@mui/joy/IconButton';
import DarkMode from '@mui/icons-material/DarkMode';
import LightMode from '@mui/icons-material/LightMode';
import { useColorScheme } from '@mui/joy/styles';

export default function DarkModeButton() {
  const { mode, setMode } = useColorScheme();

  return (
    <IconButton
      variant="outlined"
      color="neutral"
      onClick={() => {
        setMode(mode === 'dark' ? 'light' : 'dark');
      }}
    >
      {mode === 'dark' ? <LightMode /> : <DarkMode />}
    </IconButton>
  );
}
```

## Fazit

Das Frontend deiner Anwendung bietet eine übersichtliche und benutzerfreundliche Oberfläche zur Verwaltung von Geschäftsreisen. Mit Next.js und MUI Joy UI hast du leistungsstarke Tools verwendet, um eine moderne und ansprechende Benutzererfahrung zu schaffen.