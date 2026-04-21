# TP Jour 2 — Chirpy : feed dynamique + création de posts

**Durée : 1 h 15** · **Prérequis : TP jour 1 terminé (ou `rsync -av solutions/jour-1/src/ frontend/src/`)** · **Solution de référence : `solutions/jour-2/`**

## Objectif

Rendre le feed **dynamique** côté client :
- créer un nouveau post via un formulaire contrôlé + validation Zod,
- liker / unliker n'importe quel post,
- voir la liste se mettre à jour en direct.

**Tout reste en mémoire du navigateur.** Pas encore de backend (c'est pour demain).

## Ce qu'on ajoute

1. Un composant `<NewPostForm onCreate={...} />` au-dessus du feed.
2. Un composant `<LikeButton post={...} onToggle={...} />` dans chaque `<PostCard>`.
3. L'état `posts` **levé** dans `App` (plus dans une constante importée).
4. Une fonction `handleCreate(content: string)` dans `App`.
5. Une fonction `handleToggleLike(postId: string)` dans `App`.

## Contraintes techniques

1. **Formulaire contrôlé** : la `textarea` est liée à un `useState`.
2. **Validation** avec `zod` :
   - contenu non vide (après `.trim()`),
   - max 280 caractères.
3. **Compteur en live** : afficher `280 - content.length` caractères restants.
4. **Bouton submit désactivé** si la validation ne passe pas.
5. **Afficher une erreur** inline si l'utilisateur tente de soumettre un contenu invalide.
6. **Like immutable** : mettre à jour l'item via `.map()`, jamais par mutation.
7. **`key={post.id}`** — jamais l'index.
8. **Aucun `any`**, `npm run typecheck` vert.

## Ajout de dépendance

```bash
cd examples/chirpy/frontend
npm install zod
```

## Squelette de `NewPostForm`

À compléter :

```tsx
import { useState } from "react";
import { z } from "zod";

const PostSchema = z.object({
  content: z.string().trim().min(1, "Le post ne peut pas être vide").max(280, "Max 280 caractères"),
});

interface NewPostFormProps {
  onCreate: (content: string) => void;
}

export default function NewPostForm({ onCreate }: NewPostFormProps) {
  // TODO : useState pour content et error
  // TODO : handleSubmit qui valide avec PostSchema.safeParse
  // TODO : render JSX
  return null;
}
```

## Squelette du handler dans `App`

```tsx
function handleCreate(content: string) {
  const newPost: Post = {
    id: crypto.randomUUID(),
    author: CURRENT_USER,
    content,
    createdAt: new Date().toISOString(),
    likes: 0,
    likedByMe: false,
  };
  setPosts((prev) => [newPost, ...prev]);
}

function handleToggleLike(postId: string) {
  setPosts((prev) =>
    prev.map((p) =>
      p.id === postId
        ? {
            ...p,
            likes: p.likedByMe ? p.likes - 1 : p.likes + 1,
            likedByMe: !p.likedByMe,
          }
        : p,
    ),
  );
}
```

## Critères de validation

| | Critère |
|---|---|
| ✅ | Saisir un post + cliquer "Poster" ajoute le post **en tête** du feed. |
| ✅ | Le formulaire se vide après création. |
| ✅ | Impossible de poster un contenu vide (bouton désactivé). |
| ✅ | Impossible de poster > 280 caractères (message d'erreur). |
| ✅ | Compteur "caractères restants" décrémente en live. |
| ✅ | Cliquer ♥ sur un post incrémente son compteur et vire le style "active". |
| ✅ | Cliquer ♥ deux fois ramène à l'état initial. |
| ✅ | Ajouter un post ne change rien aux likes des posts existants. |

## Piège volontaire (lisez avant de coder)

Au jour 1, l'état `posts` venait de `data/seed.ts`. Ce n'est plus le cas.

Tentation : mettre `useState<Post[]>([])` dans `Feed` **et** `useState<Post[]>([])` dans `NewPostForm`.

**C'est l'anti-pattern du cours.** Levez l'état dans `App`.

## Bonus

1. **Preview en temps réel** : afficher, sous le formulaire, à quoi ressemblera le post (un `<PostCard>` en mode preview).
2. **Key bug** : changez temporairement `key={post.id}` en `key={index}` dans `Feed`, ajoutez un bouton "Supprimer le premier post", observez et expliquez le bug.
3. **Optimistic UI** : le bouton like affiche une animation de transition (CSS transition sur `transform: scale`).

## Aide

Bloqué sur Zod ? Testez dans un fichier temporaire :

```tsx
import { z } from "zod";
const S = z.object({ content: z.string().min(1) });
console.log(S.safeParse({ content: "" }));
// → { success: false, error: ZodError(...) }
console.log(S.safeParse({ content: "hello" }));
// → { success: true, data: { content: "hello" } }
```

Bloqué sur `setPosts` ? Rappelez-vous : `setPosts((prev) => [...prev, ...])`, et jamais `posts.push()`.
