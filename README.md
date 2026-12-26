from utils.logger import log  # noqa: E402
from ui.app import SmartersApp  # noqa: E402


if __name__ == "__main__":
    log.info("=== ADA TV başlatılıyor ===")
    try:
        app = SmartersApp()
        app.mainloop()
    except Exception:
        log.exception("Kritik hata oluştu")
        raise
    finally:
        log.info("=== ADA TV kapatıldı ===")
