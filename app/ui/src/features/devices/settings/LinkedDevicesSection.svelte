<script lang="ts">
  import Button from '../../../lib/components/Button.svelte';
  import FormSheet from '../../../lib/components/FormSheet.svelte';
  import IconTile from '../../../lib/components/IconTile.svelte';
  import ItemIcon from '../../../lib/components/ItemIcon.svelte';
  import ListGroup from '../../../lib/components/ListGroup.svelte';
  import ListRow from '../../../lib/components/ListRow.svelte';
  import SectionLabel from '../../../lib/components/SectionLabel.svelte';
  import { t } from '../../../lib/i18n/index.svelte';
  import { deviceIconPaths } from '../../../lib/icons/item-icons';
  import type { Device } from '../../../lib/services/types';
  import { LINKS_MAX, linkedIds, type DeviceForm } from './device-form';

  /**
   * The devices this one works together with, such as the soundbar of a TV (docs/API.md 3.12,
   * docs/UI_DESIGN.md 7.5). Their plugins hear of each other; the Hub switches nothing because of
   * a link, and stores it on both devices.
   */
  interface Props {
    device: Device;
    /** Every device of the Hub, this one too. */
    devices: readonly Device[];
    form: DeviceForm;
  }

  let { device, devices, form = $bindable() }: Props = $props();

  let picking = $state(false);
  let ticked = $state<string[]>([]);

  const others = $derived(devices.filter((each) => each.id !== device.id));
  const linked = $derived(others.filter((each) => form.linkedDevices.includes(each.id)));

  /** Whether the Hub would refuse the link: one of the two has all the links it can have. */
  function full(other: Device): boolean {
    if (ticked.includes(other.id)) return false;
    const theirs = linkedIds(other);
    return (
      ticked.length >= LINKS_MAX || (theirs.length >= LINKS_MAX && !theirs.includes(device.id))
    );
  }

  function pick(): void {
    ticked = [...form.linkedDevices];
    picking = true;
  }

  function toggle(id: string, checked: boolean): void {
    ticked = checked ? [...ticked, id] : ticked.filter((each) => each !== id);
  }

  function done(): void {
    form.linkedDevices = [...ticked].sort();
    picking = false;
  }

  function unlink(id: string): void {
    form.linkedDevices = form.linkedDevices.filter((each) => each !== id);
  }
</script>

<section aria-labelledby="ds-links">
  <SectionLabel label={t('device_links.title')} id="ds-links" />
  <p class="help">{t('device_links.help')}</p>
  <ListGroup labelledby="ds-links">
    {#each linked as other (other.id)}
      <ListRow title={other.name}>
        {#snippet leading()}
          <IconTile>
            {#snippet icon()}
              <ItemIcon icon={other.icon} paths={deviceIconPaths(other)} />
            {/snippet}
          </IconTile>
        {/snippet}
        {#snippet trailing(titleId)}
          <Button size="small" variant="text" context={titleId} onclick={() => unlink(other.id)}>
            {t('device_links.remove')}
          </Button>
        {/snippet}
      </ListRow>
    {/each}
    <ListRow
      title={t('device_links.add')}
      subtitle={others.length ? undefined : t('device_links.none')}
      disabled={others.length === 0}
      chevron
      onclick={pick}
    />
  </ListGroup>
</section>

<FormSheet
  open={picking}
  title={t('device_links.pick_title', { name: device.name })}
  closeLabel={t('actions.close')}
  submitLabel={t('actions.done')}
  onsubmit={done}
  onclose={() => (picking = false)}
>
  <ul class="choices">
    {#each others as other (other.id)}
      <li>
        <label>
          <input
            type="checkbox"
            checked={ticked.includes(other.id)}
            disabled={full(other)}
            onchange={(event) => toggle(other.id, event.currentTarget.checked)}
          />
          <span>{other.name}</span>
        </label>
      </li>
    {/each}
  </ul>
</FormSheet>

<style>
  .help {
    margin: 0 0 var(--space-2);
    color: var(--text-variant);
    font-size: var(--size-label);
    line-height: 1.5;
  }

  /* The sheet cuts what sticks out of it: room for the first row's focus ring. */
  .choices {
    margin: 0;
    padding: var(--space-1);
    list-style: none;
  }

  .choices li:not(:first-child) {
    border-top: 1px solid var(--divider);
  }

  label {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    min-height: var(--touch-min);
    color: var(--text);
    cursor: pointer;
  }

  /* The limit of links is reached. */
  label:has(input:disabled) {
    opacity: 0.38;
    cursor: not-allowed;
  }

  input {
    flex: none;
    width: 20px;
    height: 20px;
    margin: 0;
    accent-color: var(--primary);
  }

  label:focus-within {
    box-shadow: var(--focus-ring);
  }
</style>
