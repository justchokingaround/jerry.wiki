sample cr_wrapper:

```rs
use std::error::Error;

use clap::Parser;
use crunchyroll_rs::{Crunchyroll, Locale, Episode};

#[derive(Parser)]
struct Cli {
    #[arg(long)]
    eid: Option<String>,
    #[arg(long, hide_default_value = true)]
    token: Option<String>,
    #[arg(long)]
    email: Option<String>,
    #[arg(long)]
    password: Option<String>,
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn Error>> {
    let cli = Cli::parse();
    match (&cli.token, &cli.email, &cli.password) {
        (Some(token), _, _) => {
            let crunchyroll = Crunchyroll::builder()
                .locale(Locale::en_US)
                .preferred_audio_locale(Locale::ja_JP)
                .login_with_refresh_token(token)
                .await?;
            get_m3u8url(&crunchyroll, &cli).await?;
        }
        (_, Some(email), Some(password)) => {
            let crunchyroll = Crunchyroll::builder()
                .locale(Locale::en_US)
                .preferred_audio_locale(Locale::ja_JP)
                .login_with_credentials(email, password)
                .await?;
            get_m3u8url(&crunchyroll, &cli).await?;
        }
        _ => {
            Err("No token or email and password provided")?;
        }
    }

    Ok(())
}

async fn get_m3u8url(crunchyroll: &Crunchyroll, cli: &Cli) -> Result<(), Box<dyn Error>> {
    let episode: Episode = crunchyroll.media_from_id(cli.eid.clone().unwrap()).await?;
    let streams = episode.stream().await?;
    let mut default_streams = streams.hls_streaming_data(Option::from(Locale::en_US)).await?;
    default_streams.sort_by(|a, b| a.resolution.width.cmp(&b.resolution.width).reverse());
    let m3u8url = default_streams[0].hls_master_url().ok_or("No HLS master URL found")?;
    println!("{}", m3u8url);

    Ok(())
}
```

Cargo.toml dependencies:

```rs
[dependencies]
clap = { version = "4.4.18", features = ["derive"] }
crunchyroll-rs = "0.8.2"
tokio = { version = "1", features = ["full"] }
```

and jerry cfg:

```
cr_wrapper=/home/lain/cr/target/release/cr
cr_token=<secret token here>
```