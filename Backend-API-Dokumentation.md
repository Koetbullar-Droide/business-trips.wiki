Hier ist die Dokumentation für dein Backend in Next.js mit API-Endpoints, die Daten aus einer JSON-Datei verwenden:

# API Dokumentation

## Übersicht
Diese API ermöglicht es, Geschäftsreisen zu verwalten. Die Daten werden in einer JSON-Datei gespeichert und über verschiedene Endpoints abgerufen und manipuliert.

## Endpoints

### 1. GET /api

**Beschreibung:**
Ruft alle Geschäftsreisen ab.

**Request:**
- Methode: GET
- URL: `/api`

**Response:**
- Status: 200
- Body: JSON-Array aller Geschäftsreisen

**Beispiel:**
```json
[
  {
    "id": 1,
    "destination": "Berlin",
    "date": "2023-07-11",
    "purpose": "Konferenz"
  },
  ...
]
```

### 2. POST /api

**Beschreibung:**
Fügt eine neue Geschäftsreise hinzu.

**Request:**
- Methode: POST
- URL: `/api`
- Body: JSON-Objekt der neuen Geschäftsreise

**Beispiel:**
```json
{
  "destination": "München",
  "date": "2023-08-15",
  "purpose": "Meeting"
}
```

**Response:**
- Status: 201
- Body: JSON-Objekt der hinzugefügten Geschäftsreise

**Beispiel:**
```json
{
  "id": 2,
  "destination": "München",
  "date": "2023-08-15",
  "purpose": "Meeting"
}
```

### 3. PUT /api

**Beschreibung:**
Aktualisiert eine bestehende Geschäftsreise.

**Request:**
- Methode: PUT
- URL: `/api`
- Body: JSON-Objekt der aktualisierten Geschäftsreise

**Beispiel:**
```json
{
  "id": 2,
  "destination": "Hamburg",
  "date": "2023-08-20",
  "purpose": "Seminar"
}
```

**Response:**
- Status: 200
- Body: JSON-Objekt der aktualisierten Geschäftsreise

**Beispiel:**
```json
{
  "id": 2,
  "destination": "Hamburg",
  "date": "2023-08-20",
  "purpose": "Seminar"
}
```

### 4. DELETE /api

**Beschreibung:**
Löscht eine bestehende Geschäftsreise.

**Request:**
- Methode: DELETE
- URL: `/api`
- Body: JSON-Objekt mit der `id` der zu löschenden Geschäftsreise

**Beispiel:**
```json
{
  "id": 2
}
```

**Response:**
- Status: 204
- Body: null

**Fehler:**
- Status: 404, wenn die Geschäftsreise nicht gefunden wurde
- Body: JSON-Objekt mit Fehlermeldung

**Beispiel:**
```json
{
  "message": "Item not found"
}
```

### 5. GET /api/[id]

**Beschreibung:**
Ruft eine spezifische Geschäftsreise anhand der ID ab.

**Request:**
- Methode: GET
- URL: `/api/[id]`
- Parameter: `id` (Pfad-Parameter)

**Response:**
- Status: 200
- Body: JSON-Objekt der Geschäftsreise

**Beispiel:**
```json
{
  "id": 1,
  "destination": "Berlin",
  "date": "2023-07-11",
  "purpose": "Konferenz"
}
```

**Fehler:**
- Status: 404, wenn die Geschäftsreise nicht gefunden wurde
- Body: JSON-Objekt mit Fehlermeldung

**Beispiel:**
```json
{
  "message": "Object not found"
}
```

## Implementierung

### /api/index.js

```javascript
import { NextResponse } from 'next/server';
import fs from 'fs';
import path from 'path';

const dataFilePath = path.join(process.cwd(), 'data.json');

const readData = () => {
  const jsonData = fs.readFileSync(dataFilePath);
  return JSON.parse(jsonData);
};

const writeData = (data) => {
  fs.writeFileSync(dataFilePath, JSON.stringify(data, null, 2));
};

export async function GET() {
  const data = readData();
  return NextResponse.json(data);
}

export async function POST(req) {
  const newItem = await req.json();
  const currentData = readData();
  newItem.id = currentData.businessTrips.length ? currentData.businessTrips[currentData.businessTrips.length - 1].id + 1 : 1;
  currentData.businessTrips.push(newItem);
  writeData(currentData);
  return NextResponse.json(newItem, { status: 201 });
}

export async function PUT(req) {
  const updatedItem = await req.json();
  const dataToUpdate = readData();
  const index = dataToUpdate.businessTrips.findIndex(item => item.id === updatedItem.id);
  if (index === -1) {
    return NextResponse.json({ message: 'Item not found' }, { status: 404 });
  }
  dataToUpdate.businessTrips[index] = updatedItem;
  writeData(dataToUpdate);
  return NextResponse.json(updatedItem);
}

export async function DELETE(req) {
  const { id } = await req.json();
  const dataToDelete = readData();
  const filteredData = dataToDelete.businessTrips.filter(item => item.id !== id);
  if (dataToDelete.businessTrips.length === filteredData.length) {
    return NextResponse.json({ message: 'Item not found' }, { status: 404 });
  }
  dataToDelete.businessTrips = filteredData;
  writeData(dataToDelete);
  return NextResponse.json(null, { status: 204 });
}
```

### /api/[id].js

```javascript
import { NextResponse } from 'next/server';
import fs from 'fs';
import path from 'path';

const dataFilePath = path.join(process.cwd(), 'data.json');

const readData = () => {
  const jsonData = fs.readFileSync(dataFilePath);
  const parsedData = JSON.parse(jsonData);
  return parsedData.businessTrips;
};

export async function GET(request, { params }) {
  const data = readData();
  const id = Number(params.id);
  
  const object = data.find(item => item.id === id);
  if (!object) {
    return NextResponse.error('Object not found', { status: 404 });
  }
  return NextResponse.json(object);
}
```

## Datenstruktur

Die Daten werden in einer `data.json` Datei gespeichert. Die Struktur der Datei sieht wie folgt aus:

```json
{
  "businessTrips": [
    {
      "id": 1,
      "destination": "Berlin",
      "date": "2023-07-11",
      "purpose": "Konferenz"
    },
    ...
  ]
}
```

## JSON Datei Pfad

Die JSON-Datei `data.json` befindet sich im Wurzelverzeichnis des Projekts.