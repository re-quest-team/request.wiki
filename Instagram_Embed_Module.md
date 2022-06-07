# Instagram Embed Module

collections/Media/Instagram/EditView.tsx
```Typescript
import { useInstagramStore } from './store'
import { TextArea } from '@/components/Elements/FormElements/TextArea'

const EditView = () => {
  const link = useInstagramStore(state => state.link)
  const setLink = useInstagramStore(state => state.setLink)
  return (
      <TextArea
        label="Add Instagram Embed-link:"
        defaultValue={link}
        onChange={e => setLink(e.target.value)}
        rows={4}
      ></TextArea>
  )
}

export default EditView

```


collections/Media/Instagram/index.tsx
```Typescript
import { MenuAlt1Icon } from '@heroicons/react/outline'
import { IQuest } from '@/collections/types'
import EditView from './EditView'
import PlayView from './PlayView'
import { useInstagramStore } from './store'
import { Instagram } from 'react-feather'
import { CameraIcon } from '@heroicons/react/solid'

type Data = {
  link: string
}

const InstagramMedia: IQuest<Data> = {
  type: 'MEDIA_INSTAGRAM',
  title: 'Instagram',
  description: 'Hier kann ein einfacher Instagram Post angezeigt werden',
  icon: Instagram,
  EditView,
  PlayView,
  onLoad: ({ link }) =>
    useInstagramStore.setState(state => ({ ...state, link })),
  onSave: () => ({
    link: useInstagramStore.getState().link,
  }),
}

export default InstagramMedia

```

collections/Media/Instagram/store.tsx
```Typescript
import create from 'zustand'

interface InstagramState {
  link: string
  setLink: (text: string) => void
}

export const useInstagramStore = create<InstagramState>()(set => ({
  link: '',
  setLink: text => set(() => ({ link: text })),
}))

```