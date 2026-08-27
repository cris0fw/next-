# Blog next js

---

## Instalacion de paquetes:

prisma

```bash
pnpm add -D prisma
pnpm add @prisma/client
```

Sirve para autorizar paquetes que necesitan ejecutar scripts durante la instalacion

```bash
pnpm approve-builds

```

Sirve para inicializar prisma en un proyecto que todavia no tiene prisma configurado

```bash
pnpm prisma init
```

VAMOS A NECESITAR DEL BACKEND NEON.TECH (Postgreql)
(http://www.neon.com)

En neon.tech tenemos que colocar:
** connection string **

Esto me va a dar la connection string y lo pegamos en un .env
postgresql://neondb_owner:npg_Purmx8XcN4hF@ep-frosty-tooth-aytfhvyg-pooler.c-5.us-east-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require

-Luego en la raiz del proyecto creo prisma.config.ts

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
  },
  datasource: {
    url: env("DATABASE_URL"),
  },
});
```

ADVERTENCIA: Obviamente tengo que tener descargado dotenv

## Descargar Better-auth

(https://better-auth.com/docs/installation)
-seguir la documentacion:

```bash
pnpm add better-auth
```

## Creando las tablas hasta la migracion

Better Auth genere los modelos/tablas necesarios para Prisma

```bash
pnpm dlx auth@latest generate
```

Genero o actualizo el prisma client a partir de mi schema.prisma

```bash
pnpm prisma generate
```

Aplico la migracion

```bash
pnpm prisma migrate dev --name better-auth
```

Necesitamos instalar estas dependencias:

## configuracion

```bash
pnpm add @prisma/adapter-neon @neondatabase/serverless
```

-app/lib/prisma.ts

```ts
import { PrismaClient } from "@/generated/prisma/client";
import { PrismaNeon } from "@prisma/adapter-neon";

const adapter = new PrismaNeon({
  connectionString: process.env.DATABASE_URL!,
});

export const prisma = new PrismaClient({
  adapter,
});
```

-App/lib/auth.ts

```ts
import { betterAuth } from "better-auth";
import { prismaAdapter } from "better-auth/adapters/prisma";
import { prisma } from "./prisma";
import { nextCookies } from "better-auth/next-js";

export const auth = betterAuth({
  database: prismaAdapter(prisma, {
    provider: "postgresql",
  }),
  emailAndPassword: {
    enabled: true,
  },
  socialProviders: {
    github: {
      clientId: process.env.GITHUB_CLIENT_ID!,
      clientSecret: process.env.GITHUB_CLIENT_SECRET!,
      prompt: "select_account",
    },
    google: {
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
      prompt: "select_account",
    },
  },
  plugins: [nextCookies()],
});
```

Y en lib/auth-client.ts

```ts
import { createAuthClient } from "better-auth/react";
export const authClient = createAuthClient({
  /** The base URL of the server (optional if you're using the same domain) */
  baseURL: "http://localhost:3000",
});
```

# Formularios

Paquetes a descargar:

```bash
  pnpm install react-hook-form@7.62.0
```

```bash
   pnpm install zod@^4.4.3
```

```bash
   pnpm install @hookform/resolvers@^5.4.0
```

Componente Input generico reutilizable para FormValuesLogin y/o register de zod

```tsx
"use client";
import {
  Controller,
  Control,
  FieldError,
  FieldPath,
  FieldValues,
} from "react-hook-form";
import { FormValuesLogin, FormValuesRegister } from "../schemas/form.schemas";

interface Props<T extends FieldValues> {
  name: FieldPath<T>;
  control: Control<T>;
  label: string;
  type?: string;
  error?: FieldError;
  placeholder?: string;
}

export const Input = <T extends FieldValues>({
  name,
  control,
  label,
  type,
  error,
  placeholder,
}: Props<T>) => {
  return (
    <div className="space-y-2">
      <label htmlFor={name} className="text-sm font-medium">
        {label}
      </label>

      <Controller
        name={name}
        control={control}
        render={({ field }) => (
          <input
            id={name}
            type={type}
            {...field}
            className={`w-full rounded-md border border-gray-300 px-3 py-2 text-sm outline-none transition focus:border-black focus:ring-1 focus:ring-black ${
              error ? "is-invalid" : ""
            }`}
            placeholder={placeholder}
          />
        )}
      />

      {error && <p className="error">{error.message}</p>}
    </div>
  );
};
```

form.schema.ts

```ts
import { z } from "zod";

export const schema = z.object({
  email: z.email("Correo invalido").min(1, "El correo es obligatorio"),
  password: z.string().min(6, "La contraseña debe tener al menos 6 caracteres"),
});

export type FormValues = z.infer<typeof schema>;
```

register (parte logica)

```ts
"use client";
import { Input, Button, Spinner } from "@/app/components/index";
import { authClient } from "@/app/lib/auth-client";
import { type FormValues, schema } from "@/app/schemas/form.schemas";
import { zodResolver } from "@hookform/resolvers/zod";
import { useRouter } from "next/navigation";
import { useState } from "react";
import { SubmitHandler, useForm } from "react-hook-form";

const router = useRouter();
const [isLoading, setLoading] = useState(false); // Esto va en el boton de iniciar sesion
const {
  control,
  handleSubmit,
  formState: { errors },
} = useForm<FormValues>({
  resolver: zodResolver(schema),
  mode: "onBlur",
  defaultValues: {
    email: "",
    password: "",
  },
});

const onSubmit: SubmitHandler<FormValues> = async (data) => {
  // Esto va en forn en onsubmit
  setLoading(true);
  try {
    await authClient.signIn.email(
      // Si haces el formulario de registro cambia signin por singup
      {
        email: data.email,
        password: data.password,
        callbackURL: "/ ",
      },
      {
        onSuccess: () => {
          router.push("/");
        },
        onError: (err) => {
          console.log(err.error.message);
        },
      },
    );
  } catch (error) {
    console.log(error);
  } finally {
    setLoading(false);
  }
};
```

login con google y github (esto no va en register)

```tsx
const signInWithGithub = async () => {
  // Colocar en onclick boton de github
  await authClient.signIn.social({
    provider: "github",
    callbackURL: "/",
  });
};

const signInWithGoogle = async () => {
  // Colocar en onclick boton de google
  await authClient.signIn.social({
    provider: "google",
    callbackURL: "/",
  });
};
```

## Migracion a neon tech con prisma

```bash
pnpm prisma migrate dev
```

En app tengo que crear lo siguiente:
app/api/auth/[...all]/route.ts

```ts
import { auth } from "@/app/lib/auth";
import { toNextJsHandler } from "better-auth/next-js";

export const { GET, POST } = toNextJsHandler(auth.handler);
```

## Modelo de Post en prisma

```prisma
model Post {
  id String @id @default(uuid())
  title String
  slug String @unique
  content String
  imageUrl String
  views Int @default(0)
  tags String[]
  status PostStatus @default(published)
  userId String
  user User @relation(references: [id], fields: [userId], onDelete: Cascade)
  categoryId String?
  category   category? @relation(fields: [categoryId], references: [id], onDelete: Cascade)
  createdAt DateTime @default(now())
  updatedAt DateTime @default(now()) @updatedAt
}

model category {
  id String @id @default(uuid())
  name String
  userId String
  user User @relation(references: [id], fields: [userId], onDelete: Cascade)
  post Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @default(now()) @updatedAt
}

enum PostStatus {
  published
  draft
}

//En usuario agregamos estos
posts Post[]
categories category[]
savedPost String[] @default([])
```

## crear un cliente

en app/lib/prisma.ts mejoramos el archivo

```ts
import { PrismaClient } from "@/app/generated/prisma/client";
import { PrismaNeon } from "@prisma/adapter-neon";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

const adapter = new PrismaNeon({
  connectionString: process.env.DATABASE_URL!,
});

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    adapter,
  });

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

## Rutas protegidas

app/lib/auth-utils.ts

```ts
import { headers } from "next/headers";
import { auth } from "./auth";
import { redirect } from "next/navigation";

const authSession = async () => {
  const session = auth.api.getSession({ headers: await headers() });
  return session;
};

export const requireAuth = async () => {
  const session = await authSession();
  if (!session) {
    redirect("/login");
  }

  return session;
};

export const requireNoAuth = async () => {
  const session = await authSession();

  if (session) {
    redirect("/");
  }
};
```

¿Como usarlo?
-Vamos a crear un Layout dentro de app

Esto va a funcionar que cuando estemos loguados y querramos volver a register o login no va a poder retroceder

```tsx
import React from "react";
import { requireNoAuth } from "../lib/auth-utils";

interface Props {
  children: React.ReactNode;
}

const layout = async ({ children }: Props) => {
  await requireNoAuth();
  return (
    <main className="flex min-h-screen items-center justify-center">
      {children}
    </main>
  );
};

export default layout;
```

Diseñamos un Panel dashboard con su barra lateral fixed y un container:
app/components/sidebar (barra lateral)
app/(admin)/dashboard/layout.tsx (container dinamico)
app/(admin)/dashboard/page.tsx (bienvenida del dashboard)
app/(admin)/categories/page.tsx (categorias al hacer click cambia el container)

## Subir imagenes (UploadThing)

[Uploadthing](https://uploadthing.com/)

Instalar:

```bash
pnpm add uploadthing @uploadthing/react
```

app/api/uploadthing/core.ts

```ts
import { createUploadthing, type FileRouter } from "uploadthing/next";
import { UploadThingError } from "uploadthing/server";

const f = createUploadthing();

const auth = (req: Request) => ({ id: "fakeId" }); // Fake auth function

// FileRouter for your app, can contain multiple FileRoutes
export const ourFileRouter = {
  // Define as many FileRoutes as you like, each with a unique routeSlug
  imageUploader: f({
    image: {
      /**
       * For full list of options and defaults, see the File Route API reference
       * @see https://docs.uploadthing.com/file-routes#route-config
       */
      maxFileSize: "4MB",
      maxFileCount: 1,
    },
  })
    // Set permissions and file types for this FileRoute
    .middleware(async ({ req }) => {
      // This code runs on your server before upload
      const user = await auth(req);

      // If you throw, the user will not be able to upload
      if (!user) throw new UploadThingError("Unauthorized");

      // Whatever is returned here is accessible in onUploadComplete as `metadata`
      return { userId: user.id };
    })
    .onUploadComplete(async ({ metadata, file }) => {
      // This code RUNS ON YOUR SERVER after upload
      console.log("Upload complete for userId:", metadata.userId);

      console.log("file url", file.ufsUrl);

      // !!! Whatever is returned here is sent to the clientside `onClientUploadComplete` callback
      return { uploadedBy: metadata.userId };
    }),
} satisfies FileRouter;

export type OurFileRouter = typeof ourFileRouter;
```

app/api/uploadthing/route.ts

```ts
import { createRouteHandler } from "uploadthing/next";

import { ourFileRouter } from "./core";

// Export routes for Next App Router
export const { GET, POST } = createRouteHandler({
  router: ourFileRouter,

  // Apply an (optional) custom config:
  // config: { ... },
});
```

app/lib/uploadthing.ts

```ts
import {
  generateUploadButton,
  generateUploadDropzone,
} from "@uploadthing/react";

import type { OurFileRouter } from "@/app/api/uploathing/core";

export const UploadButton = generateUploadButton<OurFileRouter>();
export const UploadDropzone = generateUploadDropzone<OurFileRouter>();
```

app/components/imagenUpdater.tsx

```tsx
"use client";

import { UploadDropzone } from "@/app/lib/uploadthing";
import { OurFileRouter } from "../api/uploathing/core";
import { useState } from "react";
import Image from "next/image";
import { Button } from "@/app/components/index";
import { X } from "lucide-react";

interface Props {
  defaultUrl?: string | null;
  onChange?: (url: string) => void;
  endPoint: keyof OurFileRouter;
}

export const ImageUploader = ({ defaultUrl, onChange, endPoint }: Props) => {
  const [value, setValue] = useState<string | null>(defaultUrl ?? null);

  const [showDropzone, setShowDropzone] = useState<boolean>(!defaultUrl);

  const handleSet = (url: string | null) => {
    setValue(url);

    if (url) {
      onChange?.(url);
    }
  };

  if (!showDropzone && value) {
    return (
      <div className="relative">
        <div className="relative min-h-[200px] w-full min-w-[600px] overflow-hidden rounded-xl shadow-lg">
          <Image src={value} className="object-cover" fill alt="thumbnail" />
        </div>

        <div className="mt-3 flex gap-2">
          <Button
            type="button"
            onClick={() => {
              handleSet(null);
              setShowDropzone(true);
            }}
            className="absolute right-0 top-0 m-2 cursor-pointer rounded-full bg-white p-2 opacity-60 shadow-2xl hover:opacity-100"
          >
            <X />
          </Button>
        </div>
      </div>
    );
  }

  return (
    <div className="relative">
      <UploadDropzone
        endpoint={endPoint}
        content={{
          label: value
            ? "Drop or click to replace the image"
            : "Drop or click to upload an image",
          allowedContent: "PNG, JPG, JPEG. Up to 5MB",
        }}
        appearance={{
          button: "rounded-lg",
          container: "rounded-xl border",
        }}
        onUploadBegin={() => {}}
        onUploadError={(error: Error) => {
          console.log("Uploading image failed" + error);
        }}
        onClientUploadComplete={(res) => {
          const url = res?.[0]?.url;

          if (url) {
            handleSet(url);
            setShowDropzone(false);
          }
        }}
      />
    </div>
  );
};
```

App/components/ImageInput (Componente reutilizable para manejar imagenes)

```tsx
import {
  Control,
  Controller,
  FieldError,
  FieldPath,
  FieldValues,
} from "react-hook-form";
import { ImageUploader } from "@/app/components/index";

interface Props<T extends FieldValues> {
  name: FieldPath<T>;
  control: Control<T>;
  label: string;
  error?: FieldError;
}

export const ImageInput = <T extends FieldValues>({
  name,
  control,
  label,
  error,
}: Props<T>) => {
  return (
    <div className="space-y-2">
      {" "}
      <label className="text-sm font-medium"> {label} </label>{" "}
      <Controller
        name={name}
        control={control}
        render={({ field }) => (
          <ImageUploader
            endPoint="imageUploader"
            defaultUrl={field.value}
            onChange={field.onChange}
          />
        )}
      />{" "}
      {error && <p className="text-sm text-red-500"> {error.message} </p>}{" "}
    </div>
  );
};
```

Como se usa?

```tsx
<ImageInput
  name="imageUrl"
  control={control}
  label="Image"
  error={errors.imageUrl}
/>
```

## Etiquetas (React-Select)

[React-Select](https://react-select.com/home)

Instalar:

```bash
pnpm i --save react-select
```

Armamos un componente reutilizable para las tags:

```tsx
"use client";

import dynamic from "next/dynamic";
import { Control, Controller, FieldPath, FieldValues } from "react-hook-form";

const CreatableSelect = dynamic(() => import("react-select/creatable"), {
  ssr: false,
});

interface TagOption {
  label: string;
  value: string;
}

interface Props<T extends FieldValues> {
  name: FieldPath<T>;
  control: Control<T>;
  label: string;
  error?: string;
}

export const TagsInput = <T extends FieldValues>({
  name,
  control,
  label,
  error,
}: Props<T>) => {
  return (
    <div className="space-y-2">
      <label className="text-sm font-medium">{label}</label>

      <Controller
        name={name}
        control={control}
        render={({ field }) => (
          <CreatableSelect
            isMulti
            value={field.value}
            onChange={(value) => {
              field.onChange(value);
            }}
            onBlur={field.onBlur}
            placeholder="Escribí una etiqueta..."
            formatCreateLabel={(inputValue) => `Crear "${inputValue}"`}
          />
        )}
      />

      {error && <p className="text-sm text-red-500">{error}</p>}
    </div>
  );
};
```

Como se usa?

```tsx
<TagsInput
  name="tags"
  control={control}
  label="Etiquetas"
  error={errors.tags?.message}
/>
```

## Componente retulizable para la seleccion de estados

app/components/SelectInput

```tsx
"use client";

import {
  Control,
  Controller,
  FieldError,
  FieldPath,
  FieldValues,
} from "react-hook-form";

interface Option {
  label: string;
  value: string;
}

interface Props<T extends FieldValues> {
  name: FieldPath<T>;
  control: Control<T>;
  label: string;
  options: Option[];
  error?: FieldError;
  placeholder?: string;
}

export const SelectInput = <T extends FieldValues>({
  name,
  control,
  label,
  options,
  error,
  placeholder,
}: Props<T>) => {
  return (
    <div className="space-y-2">
      <label htmlFor={name} className="text-sm font-medium">
        {label}
      </label>

      <Controller
        name={name}
        control={control}
        render={({ field }) => (
          <select
            {...field}
            id={name}
            className="w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm outline-none transition focus:border-black focus:ring-1 focus:ring-black"
          >
            {placeholder && (
              <option value="" disabled>
                {placeholder}
              </option>
            )}

            {options.map((option) => (
              <option key={option.value} value={option.value}>
                {option.label}
              </option>
            ))}
          </select>
        )}
      />

      {error && <p className="text-sm text-red-500">{error.message}</p>}
    </div>
  );
};
```

Como usarlo?

```tsx
//PRIMERO DEFINIMOS LOS VALORES
const statusOptions = [
  {
    label: "Borrador",
    value: "draft",
  },
  {
    label: "Publicado",
    value: "published",
  },
];
```

<SelectInput
        name="status"
        control={control}
        label="Estado"
        options={statusOptions}
        error={errors.status}
        placeholder="Selecciona un estado"
      />

## Metodo de enviar un post (Este evento se coloca en el form)

```tsx

```

---
